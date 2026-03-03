# Deployment Guide - Dr. Khalaf Academic Website

---

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Vercel Deployment (Recommended)](#vercel-deployment)
3. [Netlify Deployment (Static)](#netlify-deployment)
4. [Railway Deployment](#railway-deployment)
5. [Render Deployment](#render-deployment)
6. [GitHub Pages Deployment](#github-pages-deployment)
7. [Custom Domain Setup](#custom-domain-setup)
8. [Post-Deployment Checklist](#post-deployment-checklist)

---

## Prerequisites

Before deploying, make sure you have:

1. **GitHub Account** (free) - https://github.com/signup
2. **Git installed** on your computer
3. **The project files** extracted from the ZIP

---

## Vercel Deployment (Recommended)

**Why Vercel?**
- FREE for personal projects
- Best for Next.js applications
- Automatic deployments from GitHub
- Free SSL certificate
- Fast CDN

### Step-by-Step

#### 1. Push to GitHub

```bash
# Navigate to project folder
cd dr-khalaf-academic-website

# Initialize Git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit - Dr. Khalaf Academic Website"

# Create main branch
git branch -M main

# Create GitHub repository first at: https://github.com/new
# Then add remote:
git remote add origin https://github.com/YOUR_USERNAME/dr-khalaf.git

# Push
git push -u origin main
```

#### 2. Deploy to Vercel

1. Go to **https://vercel.com/signup**
2. Sign up with GitHub
3. Click **"Add New..."** → **"Project"**
4. Select your `dr-khalaf` repository
5. Click **"Deploy"**
6. Wait ~2 minutes
7. Done! 🎉

#### 3. Your Live URLs

- **Website**: `https://dr-khalaf.vercel.app` (or your chosen name)
- **Admin Dashboard**: `https://dr-khalaf.vercel.app/admin/login`

#### 4. Login to Admin

| Field | Value |
|-------|-------|
| Email | `admin@drkhalaf.edu` |
| Password | `admin123` |

**⚠️ Change password after first login!**

---

## Netlify Deployment (Static - No CMS)

**Why Netlify?**
- FREE `.netlify.app` domain (contains "net"!)
- Great for static sites
- Easy drag-and-drop deployment
- Free SSL

**⚠️ Note**: CMS won't work on Netlify (no database support)

### Step 1: Modify Configuration

Edit `next.config.ts`:

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "export",
  trailingSlash: true,
  images: {
    unoptimized: true,
  },
  typescript: {
    ignoreBuildErrors: true,
  },
  reactStrictMode: false,
};

export default nextConfig;
```

### Step 2: Build Static Site

```bash
bun run build
# This creates an 'out' folder
```

### Step 3: Deploy

**Option A: Drag & Drop**
1. Go to **https://app.netlify.com/drop**
2. Drag the `out` folder onto the page
3. Done! 🎉

**Option B: GitHub Integration**
1. Push `out` folder to GitHub
2. Connect to Netlify
3. Set build command: leave empty
4. Set publish directory: `out`

### Step 4: Your Domain

- `https://your-site-name.netlify.app`
- Customize in Site Settings → Domain Management

---

## Railway Deployment

**Why Railway?**
- FREE $5 credit/month
- Supports databases
- Easy setup

### Step-by-Step

1. Go to **https://railway.app**
2. Sign up with GitHub
3. Click **"New Project"**
4. Select **"Deploy from GitHub repo"**
5. Choose your repository
6. Railway auto-detects Next.js
7. Add environment variable:
   - `DATABASE_URL` = `file:./db/custom.db`
8. Click **"Deploy"**

### Your URL

- `https://your-project.railway.app`

---

## Render Deployment

**Why Render?**
- FREE tier available
- Supports databases
- Good documentation

### Step-by-Step

1. Go to **https://render.com**
2. Sign up with GitHub
3. Click **"New"** → **"Web Service"**
4. Connect your GitHub repository
5. Configure:
   - **Name**: `dr-khalaf`
   - **Runtime**: Node
   - **Build Command**: `npm install && npm run db:generate && npm run build`
   - **Start Command**: `npm run start`
   - **Instance Type**: Free
6. Click **"Create Web Service"**

### Your URL

- `https://dr-khalaf.onrender.com`

---

## GitHub Pages Deployment

**Why GitHub Pages?**
- Completely FREE
- Integrated with GitHub

**⚠️ Only for static sites (no CMS)**

### Step 1: Build Static

1. Modify `next.config.ts` as shown above
2. Run `bun run build`

### Step 2: Create gh-pages Branch

```bash
# Create new branch with only out folder
git checkout --orphan gh-pages
git rm -rf .
cp -r out/* .
rm -rf out
git add .
git commit -m "Deploy to GitHub Pages"
git push origin gh-pages
```

### Step 3: Enable GitHub Pages

1. Go to repository **Settings**
2. Click **Pages** in sidebar
3. Source: **Deploy from a branch**
4. Branch: **gh-pages** / **root**
5. Click **Save**

### Your URL

- `https://YOUR_USERNAME.github.io/dr-khalaf`

---

## Custom Domain Setup

### Getting a Free Domain

1. **Freenom** (https://www.freenom.com) - Free .tk, .ml, .ga domains
2. **DuckDNS** (https://www.duckdns.org) - Free subdomain

### Connecting to Vercel

1. Go to your Vercel project
2. **Settings** → **Domains**
3. Add your custom domain
4. Update DNS records as instructed

### DNS Configuration Example

| Type | Name | Value |
|------|------|-------|
| A | @ | 76.76.21.21 |
| CNAME | www | cname.vercel-dns.com |

---

## Post-Deployment Checklist

### Immediately After Deploy

- [ ] Visit your website URL
- [ ] Check all pages load correctly
- [ ] Test language switching (EN/AR)
- [ ] Login to admin dashboard
- [ ] **CHANGE DEFAULT PASSWORD!**
- [ ] Update profile information
- [ ] Add your real photo
- [ ] Update ORCID, ResearchGate, Scopus links
- [ ] Add your publications
- [ ] Update courses
- [ ] Test contact form

### Security Checklist

- [ ] Change admin password
- [ ] Create new admin email (not the default)
- [ ] Delete seed script after setup
- [ ] Review database permissions
- [ ] Enable HTTPS (automatic on Vercel/Netlify)

### SEO Checklist

- [ ] Update meta title and description
- [ ] Add your photo (og:image)
- [ ] Submit to Google Search Console
- [ ] Create sitemap
- [ ] Add robots.txt

---

## Troubleshooting

### Build Fails on Vercel

```bash
# Clear Next.js cache
rm -rf .next
bun run build
```

### Database Not Working

```bash
# Re-seed database
bun run seed
```

### 404 Errors

- Make sure all routes are correct
- Check trailing slashes
- Verify `next.config.ts` settings

### Can't Login After Deploy

1. Clear browser cookies
2. Run seed on production:
   - Vercel: Add seed script to `package.json`
   - Or manually seed via API: `GET /api/seed`

---

## Support Commands

```bash
# Local development
bun run dev

# Build
bun run build

# Database
bun run db:push
bun run seed

# Lint
bun run lint

# Production
bun run start
```

---

**Good luck with your deployment! 🚀**
