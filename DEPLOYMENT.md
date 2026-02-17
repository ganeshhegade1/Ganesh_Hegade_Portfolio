# 🚀 Deployment Guide

Complete instructions for deploying your portfolio to various hosting platforms.

---

## 📋 Deployment Options Comparison

| Platform                | Ease       | Cost       | Cold Start | Custom Domain | Git Sync |
| ----------------------- | ---------- | ---------- | ---------- | ------------- | -------- |
| **Vercel**              | ⭐⭐⭐⭐⭐ | FREE       | <100ms     | ✅            | ✅       |
| **GitHub Pages**        | ⭐⭐⭐⭐   | FREE       | <500ms     | ✅            | ✅       |
| **Netlify**             | ⭐⭐⭐⭐⭐ | FREE       | <200ms     | ✅            | ✅       |
| **AWS S3**              | ⭐⭐⭐     | $0.50-2/mo | <200ms     | ✅            | ✗        |
| **Traditional Hosting** | ⭐⭐⭐     | $3-10/mo   | <500ms     | ✅            | ✗        |

---

## ✨ Recommended: Vercel (Easiest)

Vercel is purpose-built for Next.js/static sites with zero-configuration deployment.

### Step 1: Create Vercel Account

1. Go to [vercel.com](https://vercel.com)
2. Click **Sign Up**
3. Choose GitHub, GitLab, or Bitbucket for single-click auth
4. Verify email

### Step 2: Deploy from GitHub

#### Option A: Upload via Git (Recommended)

```bash
# 1. Initialize Git repository (if not already done)
git init
git add .
git commit -m "Initial portfolio commit"

# 2. Create GitHub repository
# Visit https://github.com/new
# Name: portfolio
# Add remote
git remote add origin https://github.com/YOUR-USERNAME/portfolio.git
git branch -M main
git push -u origin main
```

#### Option B: Import Existing Repository

1. Visit [vercel.com/import](https://vercel.com/import)
2. Click **Import Project**
3. Paste your GitHub repo URL
4. Click **Import**
5. Configure (leave defaults)
6. Click **Deploy**

### Step 3: Configure Custom Domain

1. Go to **Vercel Dashboard** → Your Project
2. Click **Settings** → **Domains**
3. Enter your custom domain (e.g., `ganesh-portfolio.com`)
4. Choose DNS provider option:
   - **Vercel DNS** (automatic): Add nameservers to domain registrar
   - **External DNS**: Add CNAME record to your DNS provider

### Step 4: SSL Certificate

✅ Automatic! Vercel provides free SSL certificate for all domains.

### Step 5: Continuous Deployment

Once connected to GitHub:

- **Automatic deployments** on every push to `main` branch
- **Preview deployments** for pull requests
- **Instant rollback** to previous versions

### Verify Deployment

```bash
# Check deployment status
vercel status

# Open live site
vercel open
```

---

## 💻 GitHub Pages (Free & Simple)

Perfect for static sites hosted directly from GitHub.

### Step 1: Repository Setup

```bash
# 1. Create GitHub repository
# Visit https://github.com/new
# Name: username.github.io (for personal page)
# or: portfolio (any name)

# 2. Clone and add files
git clone https://github.com/YOUR-USERNAME/portfolio.git
cd portfolio

# 3. Copy your files
cp index.html .
cp profile.jpg .
cp README.md .
cp CUSTOMIZATION.md .
cp DEPLOYMENT.md .

# 4. Push to GitHub
git add .
git commit -m "Initial portfolio upload"
git push origin main
```

### Step 2: Enable GitHub Pages

1. Go to **Repository Settings**
2. Scroll to **Pages** section
3. **Source**: Select `main` branch
4. **Folder**: Select `/ (root)`
5. Click **Save**

### Step 3: Custom Domain (Optional)

1. In **Pages** section, enter your custom domain
2. GitHub creates `CNAME` file automatically
3. Update domain registrar DNS:
   ```
   CNAME @ your-username.github.io
   ```

### Step 4: Enable SSL

1. Check **Enforce HTTPS** in Pages settings
2. Wait 5-10 minutes for certificate generation
3. ✅ Automatic HTTPS on all connections

### Access Your Site

```
Default: https://username.github.io/portfolio
Custom: https://your-custom-domain.com
```

---

## 🎯 Netlify (Alternative to Vercel)

Another excellent static hosting platform with great features.

### Step 1: Create Netlify Account

1. Go to [netlify.com](https://netlify.com)
2. Click **Sign up**
3. Choose GitHub authentication
4. Grant access to repositories

### Step 2: Deploy from Git

1. After login, click **New site from Git**
2. Select **GitHub**, choose repository
3. Configure:
   - **Branch to deploy**: `main`
   - **Publish directory**: `.` (root)
   - **Build command**: _(leave empty)_
4. Click **Deploy site**

### Step 3: Add Custom Domain

1. **Domain settings** → **Custom domains**
2. Enter your domain
3. Update DNS:
   ```
   CNAME your-domain.com → [netlify-assigned-domain]
   ```

### Step 4: Enable SSL

1. Check **HTTPS** in domain settings
2. Wait for Let's Encrypt certificate
3. ✅ Automatic renewal

### Advanced Features

```yaml
# Create netlify.toml in root directory
[build]
  publish = "."
  command = ""

[redirects]
  from = "/*"
  to = "/index.html"
  status = 200

[[headers]]
  for = "/*"
  [headers.values]
    Cache-Control = "public, max-age=3600"
    X-Content-Type-Options = "nosniff"
```

---

## ☁️ AWS S3 + CloudFront

For professional infrastructure with CDN.

### Step 1: Create S3 Bucket

```bash
# Using AWS CLI (install from aws.amazon.com/cli)
aws configure  # Enter Access Key ID and Secret

# Create bucket
aws s3 mb s3://portfolio-ganesh-hegade --region us-east-1

# Enable static website hosting
aws s3api put-bucket-website \
  --bucket portfolio-ganesh-hegade \
  --website-configuration file://website.json
```

**website.json:**

```json
{
  "IndexDocument": { "Suffix": "index.html" },
  "ErrorDocument": { "Key": "index.html" }
}
```

### Step 2: Upload Files

```bash
# Upload all files
aws s3 cp . s3://portfolio-ganesh-hegade --recursive \
  --exclude ".git/*" \
  --exclude ".gitignore" \
  --exclude "README.md"

# Set public read permissions
aws s3api put-bucket-acl --bucket portfolio-ganesh-hegade --acl public-read
```

### Step 3: CloudFront CDN

1. Go to CloudFront console
2. **Create distribution**
3. **Origin**: `portfolio-ganesh-hegade.s3-website-us-east-1.amazonaws.com`
4. **Settings**:
   - Default root object: `index.html`
   - Viewer protocol policy: `Redirect HTTP to HTTPS`
5. **Create distribution**

### Step 4: Custom Domain

1. Request ACM certificate for your domain
2. Update CloudFront distribution:
   - Add alternate domain names
   - Add SSL certificate
3. Update DNS:
   ```
   CNAME your-domain.com → [CloudFront domain]
   ```

### Cost Estimation

- S3 storage: ~$0.50-2/month
- CloudFront: ~$0.50-2/month (minimal traffic)
- Total: ~$1-4/month

---

## 📤 Traditional Hosting (Bluehost, GoDaddy, SiteGround)

For shared hosting with control panels.

### Step 1: Upload Files via FTP

1. Get FTP credentials from hosting provider
2. Download FTP client (FileZilla, WinSCP)
3. Connect to server:
   - Host: ftp.your-domain.com
   - Username: Your account email
   - Password: Your FTP password

4. Upload files to `public_html` or `www` folder:
   - `index.html`
   - `profile.jpg`
   - `README.md`
   - `CUSTOMIZATION.md`
   - `DEPLOYMENT.md`

### Step 2: Set Index Page

In cPanel:

1. Go to **Index Manager**
2. Select `public_html` folder
3. Ensure `index.html` is first

### Step 3: SSL Certificate

In cPanel:

1. Go to **AutoSSL** (usually automatic)
2. Or install free Let's Encrypt certificate
3. ✅ Automatic renewal

### Step 4: Verify

1. Visit `https://your-domain.com`
2. Portfolio should load

---

## 🔄 Continuous Deployment Setup

### GitHub Actions Workflow

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy Portfolio

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2

      - name: Deploy to production
        run: |
          echo "Deploying to Vercel..."
          # Add your deployment commands here
```

---

## ⚡ Performance Optimization

### Before Deployment

```bash
# 1. Compress images
convert profile.jpg -quality 85 profile.jpg

# 2. Minify HTML (optional)
# Use online minifiers or gulp/webpack

# 3. Test performance
# Visit Google PageSpeed Insights
# https://pagespeed.web.dev

# 4. SEO check
# Verify meta tags, structured data
```

### Cache Strategy

Add headers to cache assets:

**Vercel** (`vercel.json`):

```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=3600"
        }
      ]
    }
  ]
}
```

**Netlify** (`netlify.toml`):

```toml
[[headers]]
  for = "/*"
  [headers.values]
    Cache-Control = "public, max-age=3600"
```

---

## 📊 Performance Targets

After deployment, verify:

- ✅ **Page Load**: <500ms
- ✅ **Lighthouse Score**: >95/100
- ✅ **Time to First Paint**: <1s
- ✅ **Time to Interactive**: <2s
- ✅ **Core Web Vitals**: All green

### Check Performance

1. **Google PageSpeed Insights**

   ```
   https://pagespeed.web.dev
   ```

2. **GTmetrix**

   ```
   https://gtmetrix.com
   ```

3. **WebPageTest**
   ```
   https://webpagetest.org
   ```

---

## 🔒 Security Checklist

Before going live:

- [ ] **HTTPS Enabled** - All traffic encrypted
- [ ] **Security Headers** - X-Frame-Options, X-Content-Type-Options
- [ ] **No Sensitive Data** - Remove API keys, passwords
- [ ] **Email Obfuscation** - Consider email protection
- [ ] **CORS Setup** - If needed for APIs
- [ ] **Regular Backups** - Especially for databases

### Security Headers

```
Content-Security-Policy: default-src 'self'
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
X-XSS-Protection: 1; mode=block
Referrer-Policy: strict-origin-when-cross-origin
```

---

## 🐛 Troubleshooting Deployments

### Issue: 404 Error on Custom Routes

**Solution**: Add fallback to `index.html` for single-page apps

### Issue: Images Not Showing

**Solution**: Check image paths are relative, not absolute

### Issue: Slow Performance

**Solution**: Enable CDN, compress images, minimize CSS/JS

### Issue: SSL Certificate Not Working

**Solution**: Wait 24 hours, check DNS propagation, clear browser cache

### Issue: Domain Not Resolving

**Solution**: Check DNS settings, verify domain ownership, wait for propagation

---

## 📞 Support & Help

### Platform Specific Support

- **Vercel**: [docs.vercel.com](https://docs.vercel.com)
- **GitHub Pages**: [pages.github.com](https://pages.github.com)
- **Netlify**: [docs.netlify.com](https://docs.netlify.com)
- **AWS**: [docs.aws.amazon.com](https://docs.aws.amazon.com)

### DNS Propagation Tool

```
https://whatsmydns.net
```

### SSL Certificate Checker

```
https://www.sslchecker.com
```

### Domain Transfer Guide

```
https://www.icann.org/resources/pages/domains-2013-05-03-en
```

---

## 📅 Deployment Checklist

Before each deployment:

- [ ] All links tested and working
- [ ] Images optimized for web
- [ ] No console errors in DevTools
- [ ] Tested on mobile devices
- [ ] Tested in multiple browsers
- [ ] Performance score >90
- [ ] SEO checklist passed
- [ ] Security headers configured
- [ ] Backups created
- [ ] Domain DNS configured
- [ ] SSL certificate installed
- [ ] Cache strategy configured

---

## 🎉 Deployment Confirmation

After deployment, verify:

```bash
# Check site is accessible
curl https://your-domain.com

# Verify SSL certificate
echo | openssl s_client -servername your-domain.com -connect your-domain.com:443

# Check performance
curl -I https://your-domain.com
```

---

## 🚀 Next Steps After Deployment

1. **Submit to Search Engines**
   - Google Search Console
   - Bing Webmaster Tools

2. **Share on Social Media**
   - LinkedIn
   - Twitter
   - GitHub

3. **Monitor Performance**
   - Set up analytics
   - Monitor uptime
   - Track page speed

4. **Keep Updated**
   - Update content regularly
   - Fix broken links
   - Refresh projects

---

**Your portfolio is now live! 🎉**

For more help, visit the main [README.md](README.md) or [CUSTOMIZATION.md](CUSTOMIZATION.md).
