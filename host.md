# 🌐 SkillMirror — Complete Production Hosting & Deployment Guide

This guide provides step-by-step instructions for hosting the **SkillMirror** multi-agent AI career development platform in production.

---

## 🏗️ System Architecture Overview

SkillMirror consists of two main decoupled components:

1. **Frontend**: Next.js 14 App Router (React 18, Tailwind CSS, Framer Motion, Recharts)
2. **Backend**: Express.js Node API Server + SQLite3 Database (`SkillMirror.db`) + Google Gemini AI integration

---

## ⚡ Deployment Options At a Glance

| Deployment Strategy | Best For | Frontend Hosting | Backend Hosting | Database | Cost |
|---|---|---|---|---|---|
| **Option 1 (Recommended Cloud)** | Fast setup, auto-scaling, low maintenance | **Vercel** | **Render** or **Railway** | SQLite (or Render Persistent Disk) | Free Tier Available |
| **Option 2 (VPS / EC2)** | Full control, single server, persistent SQLite | **Ubuntu VPS** | **PM2 + Nginx** | Local SQLite File | $5–$10/month |

---

## 🚀 Option 1: Vercel (Frontend) + Render / Railway (Backend)

### Phase A: Prepare Repository
Ensure your codebase is committed and pushed to GitHub:
```bash
git add .
git commit -m "Prepare SkillMirror for production deployment"
git push origin main
```

---

### Phase B: Deploy Backend to Render

1. Sign up / log in to [Render.com](https://render.com/).
2. Click **New +** → **Web Service**.
3. Connect your GitHub repository.
4. Set the following build and start configurations:
   - **Name**: `skillmirror-backend`
   - **Root Directory**: `backend`
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
   - **Instance Type**: Free or Starter
5. Add Environment Variables under **Environment**:
   ```ini
   PORT=5001
   NODE_ENV=production
   JWT_SECRET=your_super_secret_production_jwt_key_2026
   GEMINI_API_KEY=your_google_gemini_api_key_here
   FRONTEND_URL=https://your-frontend-domain.vercel.app
   ```
6. Click **Create Web Service**. Note down your assigned backend URL (e.g. `https://skillmirror-backend.onrender.com`).

> 💡 **Persistent Storage Note for Render**: Render free tier restarts disk state. For long-term SQLite database persistence, attach a **Persistent Disk** mounted at `/app/backend/SkillMirror.db` in Render settings, or use Railway with a volume.

---

### Phase C: Deploy Frontend to Vercel

1. Log in to [Vercel](https://vercel.com/).
2. Click **Add New...** → **Project**.
3. Import your `SkillMirror` GitHub repository.
4. Configure Project Settings:
   - **Framework Preset**: `Next.js`
   - **Root Directory**: Click `Edit` and select `frontend`
   - **Build Command**: `npm run build`
   - **Output Directory**: `.next`
5. Add Environment Variables:
   ```ini
   NEXT_PUBLIC_BACKEND_URL=https://skillmirror-backend.onrender.com
   GEMINI_API_KEY=your_google_gemini_api_key_here
   NEXT_PUBLIC_GEMINI_API_KEY=your_google_gemini_api_key_here
   ```
6. Click **Deploy**. Vercel will build and assign your domain (e.g., `https://skillmirror.vercel.app`).

---

## 🖥️ Option 2: Single VPS Deployment (Ubuntu 22.04 LTS)

Ideal for hosting both Frontend & Backend on a single DigitalOcean Droplet, AWS EC2, or Linode server with a persistent SQLite database.

### Step 1: Server Initial Setup
SSH into your server:
```bash
ssh root@YOUR_SERVER_IP
```

Update system packages and install Node.js 20 LTS, Git, and Nginx:
```bash
sudo apt update && sudo apt upgrade -y
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs git nginx build-essential
sudo npm install -g pm2
```

---

### Step 2: Clone & Build Project
```bash
mkdir -p /var/www
cd /var/www
git clone https://github.com/YOUR_USERNAME/SkillMirror.git
cd SkillMirror
```

#### Setup Backend Environment:
```bash
cd backend
npm install
cat << 'EOF' > .env
PORT=5001
NODE_ENV=production
JWT_SECRET=prod_secret_key_skillmirror_2026
GEMINI_API_KEY=your_gemini_api_key
FRONTEND_URL=https://yourdomain.com
EOF
```

#### Setup Frontend Environment & Build:
```bash
cd ../frontend
npm install
cat << 'EOF' > .env.production
NEXT_PUBLIC_BACKEND_URL=https://yourdomain.com
GEMINI_API_KEY=your_gemini_api_key
NEXT_PUBLIC_GEMINI_API_KEY=your_gemini_api_key
EOF

npm run build
```

---

### Step 3: Configure PM2 Process Manager

Create PM2 ecosystem file in project root `/var/www/SkillMirror/ecosystem.config.js`:
```js
module.exports = {
  apps: [
    {
      name: 'skillmirror-backend',
      script: './backend/server.js',
      cwd: '/var/www/SkillMirror',
      env: {
        NODE_ENV: 'production',
        PORT: 5001
      }
    },
    {
      name: 'skillmirror-frontend',
      script: 'node_modules/next/dist/bin/next',
      args: 'start -p 3000',
      cwd: '/var/www/SkillMirror/frontend',
      env: {
        NODE_ENV: 'production',
        PORT: 3000
      }
    }
  ]
};
```

Start applications with PM2 and configure auto-start on server boot:
```bash
cd /var/www/SkillMirror
pm2 start ecosystem.config.js
pm2 save
pm2 startup
```

---

### Step 4: Configure Nginx Reverse Proxy & SSL (HTTPS)

Create Nginx configuration file `/etc/nginx/sites-available/skillmirror`:
```nginx
server {
    server_name yourdomain.com www.yourdomain.com;

    # Frontend Reverse Proxy (Next.js)
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    # Backend API Reverse Proxy (Express)
    location /api/ {
        proxy_pass http://localhost:5001/api/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # SSE Streaming timeout support for Sarthi AI
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

Enable Nginx site and test configuration:
```bash
sudo ln -s /etc/nginx/sites-available/skillmirror /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

Install Free SSL Certificate with Let's Encrypt Certbot:
```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

---

## 🔒 Environment Variables Reference Checklist

| Variable Name | Required By | Description | Example |
|---|---|---|---|
| `PORT` | Backend | Port for Express server | `5001` |
| `NODE_ENV` | Backend & Frontend | Environment mode | `production` |
| `JWT_SECRET` | Backend | JWT token signing key | `secure_random_string` |
| `GEMINI_API_KEY` | Backend & Frontend | Google Gemini API key | `AIzaSy...` |
| `NEXT_PUBLIC_GEMINI_API_KEY` | Frontend | Gemini key for client components | `AIzaSy...` |
| `NEXT_PUBLIC_BACKEND_URL` | Frontend | Public API endpoint URL | `https://yourdomain.com` |

---

## 🗄️ SQLite Database Backup Strategy

For production VPS hosting, create a daily automated SQLite database backup:

```bash
sudo mkdir -p /var/backups/skillmirror
```

Add a daily crontab entry (`crontab -e`):
```cron
0 2 * * * sqlite3 /var/www/SkillMirror/backend/SkillMirror.db ".backup '/var/backups/skillmirror/db_$(date +\%Y\%m\%d).db'"
```

---

## ✅ Deployment Checklist

- [ ] All environment variables configured in production.
- [ ] Backend running and accessible over HTTPS.
- [ ] Next.js frontend built with `npm run build` with zero errors.
- [ ] Nginx configured with SSE streaming timeout support (`proxy_read_timeout 3600s`).
- [ ] SSL HTTPS certificate installed via Certbot.
- [ ] SQLite database backup scheduled.
