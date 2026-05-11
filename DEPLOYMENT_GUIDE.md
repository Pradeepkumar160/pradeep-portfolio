# Space Portfolio - Deployment Guide

## 🚀 Complete Deployment Instructions

This guide covers deploying your space portfolio to various platforms.

---

## 1. Vercel (Recommended)

Vercel is the official Next.js hosting platform. It's the easiest and fastest way to deploy.

### Prerequisites
- GitHub account
- Vercel account (free at https://vercel.com)

### Steps

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourprofile/space-portfolio.git
   git push -u origin main
   ```

2. **Connect to Vercel**
   - Go to https://vercel.com/new
   - Click "Import Git Repository"
   - Select your GitHub repository
   - Click "Import"

3. **Configure Project**
   - Framework: Next.js
   - Root Directory: ./
   - Build Command: `npm run build`
   - Output Directory: `.next`

4. **Deploy**
   - Click "Deploy"
   - Wait for deployment to complete
   - Your site will be live at `yourproject.vercel.app`

5. **Custom Domain** (Optional)
   - Go to Project Settings → Domains
   - Add your custom domain
   - Follow DNS configuration instructions

### Environment Variables
If you have `.env.local` variables:
1. Go to Settings → Environment Variables
2. Add each variable
3. Redeploy

---

## 2. Netlify

### Prerequisites
- GitHub account
- Netlify account (free at https://netlify.com)

### Steps

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourprofile/space-portfolio.git
   git push -u origin main
   ```

2. **Connect to Netlify**
   - Go to https://app.netlify.com
   - Click "Add new site" → "Import an existing project"
   - Choose GitHub
   - Select your repository

3. **Configure Build Settings**
   - Build command: `npm run build`
   - Publish directory: `.next`
   - Node version: 18 or higher

4. **Deploy**
   - Click "Deploy site"
   - Wait for deployment
   - Your site will be live at `yoursite.netlify.app`

5. **Custom Domain** (Optional)
   - Go to Site settings → Domain management
   - Add your custom domain
   - Update DNS records

### Environment Variables
1. Go to Site settings → Build & deploy → Environment
2. Add your variables
3. Trigger a new deploy

---

## 3. GitHub Pages

### Prerequisites
- GitHub account
- Custom domain (optional)

### Steps

1. **Update Configuration**

   Edit `next.config.js`:
   ```javascript
   /** @type {import('next').NextConfig} */
   const nextConfig = {
     output: 'export',
     basePath: '/space-portfolio',  // If using project repo
     // Remove basePath if using user/org repo
   };
   
   module.exports = nextConfig;
   ```

2. **Build Project**
   ```bash
   npm run build
   ```

3. **Create GitHub Action**

   Create `.github/workflows/deploy.yml`:
   ```yaml
   name: Deploy to GitHub Pages
   
   on:
     push:
       branches: [main]
   
   jobs:
     build-and-deploy:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v3
         
         - name: Setup Node.js
           uses: actions/setup-node@v3
           with:
             node-version: '18'
         
         - name: Install dependencies
           run: npm install --legacy-peer-deps
         
         - name: Build
           run: npm run build
         
         - name: Deploy
           uses: peaceiris/actions-gh-pages@v3
           with:
             github_token: ${{ secrets.GITHUB_TOKEN }}
             publish_dir: ./out
   ```

4. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Add GitHub Pages deployment"
   git push
   ```

5. **Enable GitHub Pages**
   - Go to Repository Settings → Pages
   - Source: Deploy from a branch
   - Branch: gh-pages
   - Folder: / (root)

6. **Custom Domain** (Optional)
   - Go to Settings → Pages
   - Add custom domain
   - Update DNS records

---

## 4. AWS Amplify

### Prerequisites
- AWS account
- GitHub account

### Steps

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourprofile/space-portfolio.git
   git push -u origin main
   ```

2. **Connect to AWS Amplify**
   - Go to AWS Amplify Console
   - Click "New app" → "Host web app"
   - Select GitHub
   - Authorize and select your repository

3. **Configure Build Settings**
   - Branch: main
   - Build command: `npm run build`
   - Output directory: `.next`

4. **Deploy**
   - Click "Save and deploy"
   - Wait for deployment
   - Your site will be live at `yoursite.amplifyapp.com`

---

## 5. Docker Deployment

### Prerequisites
- Docker installed
- Docker Hub account (optional)

### Steps

1. **Create Dockerfile**

   Create `Dockerfile` in root:
   ```dockerfile
   FROM node:18-alpine AS builder
   
   WORKDIR /app
   
   COPY package*.json ./
   RUN npm install --legacy-peer-deps
   
   COPY . .
   RUN npm run build
   
   FROM node:18-alpine
   
   WORKDIR /app
   
   COPY --from=builder /app/node_modules ./node_modules
   COPY --from=builder /app/.next ./.next
   COPY --from=builder /app/public ./public
   COPY --from=builder /app/package*.json ./
   
   EXPOSE 3000
   
   CMD ["npm", "start"]
   ```

2. **Create .dockerignore**

   Create `.dockerignore`:
   ```
   node_modules
   .next
   .git
   .gitignore
   README.md
   .env
   .env.local
   ```

3. **Build Docker Image**
   ```bash
   docker build -t space-portfolio:latest .
   ```

4. **Run Docker Container**
   ```bash
   docker run -p 3000:3000 space-portfolio:latest
   ```

5. **Push to Docker Hub** (Optional)
   ```bash
   docker tag space-portfolio:latest yourprofile/space-portfolio:latest
   docker push yourprofile/space-portfolio:latest
   ```

---

## 6. Traditional VPS/Server

### Prerequisites
- VPS with Node.js installed
- SSH access
- Domain name

### Steps

1. **Setup Server**
   ```bash
   # Update system
   sudo apt update && sudo apt upgrade -y
   
   # Install Node.js
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt install -y nodejs
   
   # Install PM2 (process manager)
   sudo npm install -g pm2
   ```

2. **Clone Repository**
   ```bash
   cd /var/www
   git clone https://github.com/yourprofile/space-portfolio.git
   cd space-portfolio
   ```

3. **Install Dependencies**
   ```bash
   npm install --legacy-peer-deps
   npm run build
   ```

4. **Start with PM2**
   ```bash
   pm2 start npm --name "space-portfolio" -- start
   pm2 startup
   pm2 save
   ```

5. **Setup Nginx Reverse Proxy**

   Create `/etc/nginx/sites-available/space-portfolio`:
   ```nginx
   server {
       listen 80;
       server_name yourdomain.com;
   
       location / {
           proxy_pass http://localhost:3000;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_cache_bypass $http_upgrade;
       }
   }
   ```

6. **Enable Site**
   ```bash
   sudo ln -s /etc/nginx/sites-available/space-portfolio /etc/nginx/sites-enabled/
   sudo nginx -t
   sudo systemctl restart nginx
   ```

7. **Setup SSL with Let's Encrypt**
   ```bash
   sudo apt install certbot python3-certbot-nginx
   sudo certbot --nginx -d yourdomain.com
   ```

---

## 7. Render

### Prerequisites
- Render account (free at https://render.com)
- GitHub account

### Steps

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourprofile/space-portfolio.git
   git push -u origin main
   ```

2. **Connect to Render**
   - Go to https://dashboard.render.com
   - Click "New" → "Web Service"
   - Connect GitHub account
   - Select your repository

3. **Configure**
   - Name: space-portfolio
   - Environment: Node
   - Build command: `npm install --legacy-peer-deps && npm run build`
   - Start command: `npm start`

4. **Deploy**
   - Click "Create Web Service"
   - Wait for deployment
   - Your site will be live at `yoursite.onrender.com`

---

## 8. Railway

### Prerequisites
- Railway account (free at https://railway.app)
- GitHub account

### Steps

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourprofile/space-portfolio.git
   git push -u origin main
   ```

2. **Connect to Railway**
   - Go to https://railway.app
   - Click "New Project" → "Deploy from GitHub repo"
   - Select your repository

3. **Configure**
   - Railway auto-detects Next.js
   - Add environment variables if needed
   - Click "Deploy"

4. **Custom Domain** (Optional)
   - Go to Project Settings
   - Add custom domain
   - Update DNS records

---

## 🔒 Security Best Practices

1. **Environment Variables**
   - Never commit `.env.local`
   - Use platform's environment variable settings
   - Keep API keys secure

2. **HTTPS**
   - Always use HTTPS
   - Use Let's Encrypt for free SSL
   - Redirect HTTP to HTTPS

3. **Headers Security**
   - Add security headers in `next.config.js`
   - Use Content Security Policy
   - Enable CORS properly

4. **Monitoring**
   - Setup error tracking (Sentry)
   - Monitor performance
   - Setup alerts

---

## 📊 Performance Tips

1. **Image Optimization**
   - Use Next.js Image component
   - Optimize images before uploading
   - Use modern formats (WebP)

2. **Caching**
   - Enable browser caching
   - Use CDN for static assets
   - Cache API responses

3. **Code Splitting**
   - Next.js does this automatically
   - Monitor bundle size
   - Lazy load components

4. **Database**
   - Use connection pooling
   - Optimize queries
   - Add indexes

---

## 🐛 Troubleshooting

### Build Fails
```bash
# Clear cache and rebuild
rm -rf .next node_modules
npm install --legacy-peer-deps
npm run build
```

### Port Already in Use
```bash
# Find and kill process
lsof -ti:3000 | xargs kill -9
```

### Memory Issues
- Increase Node memory: `NODE_OPTIONS=--max-old-space-size=4096`
- Optimize images
- Split large components

### Slow Performance
- Check bundle size: `npm run build -- --analyze`
- Optimize images
- Enable caching
- Use CDN

---

## ✅ Deployment Checklist

- [ ] Build project locally: `npm run build`
- [ ] Test production build: `npm start`
- [ ] Update environment variables
- [ ] Setup custom domain
- [ ] Enable HTTPS/SSL
- [ ] Configure monitoring
- [ ] Test all links and forms
- [ ] Check mobile responsiveness
- [ ] Verify SEO meta tags
- [ ] Setup backups
- [ ] Document deployment process

---

## 📚 Additional Resources

- [Next.js Deployment Documentation](https://nextjs.org/docs/deployment)
- [Vercel Documentation](https://vercel.com/docs)
- [Netlify Documentation](https://docs.netlify.com)
- [AWS Amplify Documentation](https://docs.amplify.aws)

---

**Happy deploying! 🚀**
