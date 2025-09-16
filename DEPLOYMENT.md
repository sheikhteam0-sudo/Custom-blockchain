# RIM CHAIN Explorer - Deployment Guide

## 🚀 Deployment Options

### 1. Vercel (Recommended for Frontend)

#### Prerequisites
- GitHub account
- Vercel account

#### Steps
1. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Ready for deployment"
   git push origin main
   ```

2. **Deploy to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Configure environment variables:
     - `BACKEND_URL`: Your backend URL
   - Click "Deploy"

3. **Configure Domain** (Optional)
   - Go to Project Settings → Domains
   - Add your custom domain

### 2. Netlify

#### Steps
1. **Build Locally**
   ```bash
   npm run build
   ```

2. **Deploy to Netlify**
   - Go to [netlify.com](https://netlify.com)
   - Drag and drop your `.next` folder
   - Or connect your GitHub repository

3. **Configure Environment Variables**
   - Go to Site Settings → Environment Variables
   - Add `BACKEND_URL`

### 3. Docker Deployment

#### Local Docker
```bash
# Build and run with Docker Compose
docker-compose up --build

# Access the application
# Frontend: http://localhost:3000
# Backend: http://localhost:3001
```

#### Production Docker
```bash
# Build production image
docker build -t rim-chain-explorer .

# Run container
docker run -p 3000:3000 -e BACKEND_URL=your-backend-url rim-chain-explorer
```

### 4. Backend Deployment

#### Railway
1. Go to [railway.app](https://railway.app)
2. Connect GitHub repository
3. Select the `server` folder
4. Deploy automatically

#### Heroku
1. Install Heroku CLI
2. Create Heroku app
   ```bash
   heroku create rim-chain-backend
   ```
3. Deploy
   ```bash
   cd server
   git subtree push --prefix=server heroku main
   ```

#### DigitalOcean App Platform
1. Go to [DigitalOcean App Platform](https://cloud.digitalocean.com/apps)
2. Create new app
3. Connect GitHub repository
4. Configure build settings:
   - Source Directory: `server`
   - Build Command: `npm install`
   - Run Command: `npm start`

## 🔧 Environment Variables

### Frontend
```env
BACKEND_URL=https://your-backend-url.com
NEXT_PUBLIC_WS_URL=wss://your-backend-url.com/ws
```

### Backend
```env
NODE_ENV=production
PORT=3001
DATABASE_URL=./data/blockchain.db
```

## 📊 Monitoring

### Performance Monitoring
- Built-in performance monitor (bottom-right corner)
- Real-time metrics display
- Cache hit rates and response times

### Health Checks
- Frontend: `GET /api/health`
- Backend: `GET /api/health`

## 🔒 Security

### SSL/HTTPS
- Vercel/Netlify provide automatic SSL
- For custom domains, ensure SSL certificates

### Environment Variables
- Never commit sensitive data
- Use platform-specific secret management

### CORS Configuration
- Backend CORS is configured for production domains
- Update `server/middleware/security.js` for custom domains

## 🚀 Quick Deploy Commands

### Vercel CLI
```bash
npm i -g vercel
vercel --prod
```

### Netlify CLI
```bash
npm i -g netlify-cli
netlify deploy --prod
```

### Docker Production
```bash
docker-compose -f docker-compose.prod.yml up -d
```

## 📈 Scaling

### Frontend Scaling
- Vercel/Netlify auto-scale
- CDN distribution included
- Edge functions for global performance

### Backend Scaling
- Use load balancers for multiple instances
- Database connection pooling
- Redis for session storage

## 🔄 CI/CD Pipeline

### GitHub Actions Example
```yaml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
```

## 📞 Support

For deployment issues:
1. Check the logs in your deployment platform
2. Verify environment variables
3. Ensure backend is accessible
4. Check CORS configuration

## 🎯 Production Checklist

- [ ] Environment variables configured
- [ ] SSL certificate active
- [ ] Backend API accessible
- [ ] Database persistent storage
- [ ] Monitoring enabled
- [ ] Error tracking configured
- [ ] Performance optimization applied
- [ ] Security headers configured


