# 🚀 Quick Start Guide

Get your portfolio up and running in 5 minutes!

---

## ⚡ 5-Minute Setup

### Step 1: Download/Clone

```bash
git clone https://github.com/ganeshhegade1/portfolio.git
cd portfolio
```

### Step 2: Add Your Profile Photo

- Replace `profile.jpg` with your image
- Ensure it's square aspect ratio (500x500px minimum)

### Step 3: Update Basic Info

Open `index.html` and find these sections:

**Line ~869** - Update your name:

```html
<h1 class="gradient-text">YOUR NAME</h1>
```

**Line ~871** - Update your subtitle:

```html
<div class="subtitle">Your Title • Your Focus • Your Specialty</div>
```

**Line ~881** - Update your email:

```html
<a href="mailto:your-email@example.com">your-email@example.com</a>
```

### Step 4: Deploy (Choose One)

#### Option A: Vercel (Recommended - 2 clicks)

1. Go to [vercel.com](https://vercel.com)
2. Import your GitHub repo
3. Done! 🎉

#### Option B: GitHub Pages (Free)

```bash
git add .
git commit -m "Initial portfolio"
git push origin main
```

Then enable GitHub Pages in repository settings.

#### Option C: Netlify (Alternative)

1. Go to [netlify.com](https://netlify.com)
2. Connect your GitHub repo
3. Deploy! 🚀

### Step 5: Access Live

- **Vercel**: `https://portfolio-[random].vercel.app`
- **GitHub Pages**: `https://username.github.io/portfolio`
- **Netlify**: `https://portfolio.netlify.app`

---

## 🎯 Common Updates

### Update Resume Link

Find line ~913:

```html
<a href="YOUR_RESUME_URL">Download Resume</a>
```

### Update Project Links

Find projects section (~1350):

```html
<a href="LIVE_PROJECT_URL">Live Demo</a> <a href="GITHUB_REPO_URL">GitHub</a>
```

### Update Contact Links

Find contact section (~1600):

```html
<a href="https://github.com/YOUR-USERNAME">GitHub</a>
<a href="https://linkedin.com/in/YOUR-PROFILE">LinkedIn</a>
```

### Add Custom Domain

After deployment:

1. Go to domain registrar (GoDaddy, Namecheap, etc.)
2. Update DNS nameservers or CNAME
3. Platform (Vercel/GitHub/Netlify) provides instructions
4. Wait 24 hours for propagation

---

## ✨ Pro Tips

### Tip 1: Keep It Updated

- Update projects quarterly
- Refresh certifications yearly
- Keep resume link current

### Tip 2: SEO Optimization

- Meta tags already optimized
- Verify with Google Search Console
- Submit sitemap: `your-domain.com/sitemap.xml` (auto-generated)

### Tip 3: Analytics

Add Google Analytics (optional):

```html
<!-- Add before </head> -->
<script
  async
  src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"
></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag() {
    dataLayer.push(arguments);
  }
  gtag("js", new Date());
  gtag("config", "GA_MEASUREMENT_ID");
</script>
```

### Tip 4: Share Widely

- LinkedIn post
- Twitter/X
- GitHub README
- Dev.to article

---

## 📁 File Structure

```
portfolio/
├── index.html              ← Main file (edit here!)
├── profile.jpg             ← Replace with yours
├── README.md               ← Read this first
├── CUSTOMIZATION.md        ← Detailed customization
├── DEPLOYMENT.md           ← Deployment options
├── LICENSE                 ← MIT License
└── .gitignore              ← Git ignore file
```

---

## ✅ Verification Checklist

Before sharing:

- [ ] Name and photo updated
- [ ] Contact email correct
- [ ] Resume download link works
- [ ] All project links are live
- [ ] Certification links verified
- [ ] No spelling errors
- [ ] Mobile looks good
- [ ] All social links work

---

## 🆘 Troubleshooting

| Problem              | Solution                                     |
| -------------------- | -------------------------------------------- |
| Photo not showing    | Check `profile.jpg` exists & path is correct |
| Links broken         | Verify URLs start with `https://`            |
| Mobile looks weird   | Clear browser cache (Ctrl+Shift+Delete)      |
| Deployment failed    | Check [DEPLOYMENT.md](DEPLOYMENT.md)         |
| Can't find a section | Use Ctrl+F to search HTML                    |
| Colors look off      | Check CSS in `<style>` section               |

---

## 📚 Learn More

- **Customization**: See [CUSTOMIZATION.md](CUSTOMIZATION.md)
- **Deployment**: See [DEPLOYMENT.md](DEPLOYMENT.md)
- **Details**: See [README.md](README.md)

---

## 🎉 Next Steps

Once live:

1. ✅ Share on LinkedIn
2. ✅ Add to resume
3. ✅ Tell your network
4. ✅ Update regularly
5. ✅ Monitor visitor stats

---

## 💡 Ideas to Enhance

- Add blog section
- Include testimonials
- Add newsletter signup
- Integrate contact form
- Add dark/light theme toggle
- Include video walkthrough
- Add case studies

---

**Questions?** Check [README.md](README.md) or create an issue!

**Ready?** Deploy now! 🚀
