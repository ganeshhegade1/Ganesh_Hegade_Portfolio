# 🎨 Customization Guide

Complete guide to personalizing this portfolio template for your own use.

---

## 📝 Basic Customization (5 minutes)

### 1. Profile Photo

Replace your profile picture:

```html
<!-- Find this line (around line 871) -->
<img src="profile.jpg" alt="profile" />

<!-- Make sure your image is named profile.jpg or update the path -->
```

**Image Requirements:**

- Format: JPG, PNG, or WebP
- Size: 500x500px minimum (square aspect ratio)
- Location: Same directory as `index.html`
- File size: <500KB for performance

---

### 2. Hero Section - Name & Subtitle

```html
<!-- Around line 867-869 -->
<h1 class="gradient-text">YOUR NAME HERE</h1>
<div class="subtitle">Your Custom Title • Your Focus Area • Your Specialty</div>
```

**Examples:**

- "Data Engineer • Analytics Professional • Big Data"
- "Full Stack Developer • AI/ML Specialist • Tech Innovator"
- "Product Manager • Startup Founder • Growth Hacker"

---

### 3. Recruiter Info Bar

```html
<!-- Around lines 878-888 -->
<div class="recruiter-info">
  <p><i class="fas fa-map-marker-alt"></i> Your City, Country</p>
  <p><span class="status"></span><strong>Availability Status</strong></p>
  <p>
    <i class="fas fa-briefcase"></i> Open to
    <strong>Your Target Roles</strong>
  </p>
  <p>
    <i class="fas fa-envelope"></i>
    <a href="mailto:your-email@example.com">your-email@example.com</a>
  </p>
</div>
```

---

### 4. Contact Information

```html
<!-- Update in multiple places: -->

<!-- Hero section footer -->
<a href="mailto:your-email@example.com">your-email@example.com</a>

<!-- Contact section (ensure consistency) -->
<a href="https://github.com/your-username">GitHub</a>
<a href="https://linkedin.com/in/your-profile">LinkedIn</a>
<a href="https://twitter.com/your-handle">Twitter</a>
```

---

### 5. About Me Section

```html
<!-- Around line 937 -->
<p>
  Your professional summary here. Keep it concise (3-4 sentences). Highlight key
  experiences, specializations, and career focus. Include specific technologies
  and measurable achievements.
</p>
```

**Best Practices:**

- ✅ Lead with strongest credentials
- ✅ Include 2-3 key technologies
- ✅ Mention years of experience
- ✅ End with career direction/goals

---

## 📊 Impact Highlights Customization

```html
<!-- Around lines 959-986 -->
<div class="highlights-grid">
  <div class="highlight">
    <p><i class="fas fa-icon"></i> <strong>METRIC VALUE</strong> Description</p>
  </div>
  <!-- Repeat for up to 6 highlights -->
</div>
```

**Available Icons:**

- `fa-bar-chart` - Statistics
- `fa-database` - Data records
- `fa-chart-line` - Growth
- `fa-tachometer-alt` - Speed/Performance
- `fa-rocket` - Launch/Growth
- `fa-check-circle` - Achievements
- [More FontAwesome icons](https://fontawesome.com/icons)

**Impact Statement Examples:**

- "**5+ Projects** Deployed to Production"
- "**500K+ Users** Impacted by Solutions"
- "**40% Performance** Improvement Achieved"
- "**100+ Commits** Contributing to Open Source"

---

## 💻 Skills Section Customization

### Add/Remove Skill Tabs

```html
<!-- Around line 1006 -->
<div class="tabs">
  <button class="tab-btn active" onclick="switchTab('tab-id')">Tab Name</button>
</div>

<!-- And add corresponding content -->
<div id="tab-id" class="tab-content">
  <div class="skills-grid">
    <!-- Skill items here -->
  </div>
</div>
```

### Individual Skill Items

```html
<div class="skill-item">
  <strong> <i class="fas fa-icon"></i> Skill Name </strong>
  <p>Brief description of this skill and its applications</p>
</div>
```

**Skill Item Icons:**

- `fa-code` - Programming
- `fa-database` - Databases
- `fa-cloud` - Cloud platforms
- `fa-cogs` - DevOps/Tools
- `fa-cube` - Architecture
- `fa-bug` - Debugging
- `fa-link` - APIs
- `fa-project-diagram` - Design

---

## 🏢 Professional Experience

### Add Work Experience

```html
<!-- Around line 1220 -->
<div class="experience-item">
  <div class="experience-header">
    <div>
      <h3 class="experience-title">
        <i class="fas fa-building"></i> Company Name
      </h3>
      <p style="color: #ccc; margin-top: 5px">Job Title</p>
    </div>
    <div class="experience-date">Start Date – End Date</div>
  </div>

  <p style="color: #ccc; margin-bottom: 15px">
    Brief overview of role and responsibilities
  </p>

  <div>
    <strong style="color: #00eaff">Key Achievements:</strong>
    <div class="impact-item">Achievement description with metrics</div>
    <div class="impact-item">Another achievement</div>
  </div>

  <div class="tech-stack">
    <span class="tech-tag">Technology1</span>
    <span class="tech-tag">Technology2</span>
  </div>
</div>
```

---

## 🚀 Featured Projects Customization

### Update Project Card

```html
<!-- Around line 1334 -->
<div class="project-card">
  <div class="project-title"><i class="fas fa-icon"></i> Project Name</div>
  <p style="color: #ccc; margin-bottom: 15px; font-weight: 500">
    One-line project description highlighting key innovation
  </p>
  <ul class="project-highlights">
    <li>
      <strong>Technical Achievement 1:</strong> Specific implementation details
    </li>
    <li><strong>Technical Achievement 2:</strong> More specific details</li>
    <li>
      <strong>Performance Metric:</strong> Measurable impact (e.g., 50% faster)
    </li>
    <li><strong>Architecture Highlight:</strong> System design choices</li>
  </ul>
  <div class="tech-stack">
    <span class="tech-tag">Tech1</span>
    <span class="tech-tag">Tech2</span>
    <span class="tech-tag">Tech3</span>
  </div>
  <div style="margin-top: 15px; display: flex; gap: 12px">
    <a href="PROJECT_LIVE_URL" class="button" target="_blank">
      <i class="fas fa-external-link-alt"></i> Live Demo
    </a>
    <a href="GITHUB_REPO_URL" class="button" target="_blank">
      <i class="fab fa-github"></i> GitHub
    </a>
  </div>
</div>
```

**Project Icons:**

- `fa-users` - Collaboration tools
- `fa-robot` - AI/ML projects
- `fa-chart-line` - Analytics tools
- `fa-mobile-alt` - Mobile apps
- `fa-globe` - Web projects
- `fa-database` - Data projects
- `fa-rocket` - Innovative projects

---

## 🏆 Certifications Customization

### Add Certification Card

```html
<!-- Around line 1468 -->
<div class="cert-card">
  <div class="cert-icon"><i class="fas fa-certificate"></i></div>
  <h3>Certification Name</h3>
  <p>Short description</p>
  <p style="color: #999; font-size: 12px; margin-top: 8px">Provider Name</p>
  <p style="margin-top: 12px">
    <a href="CREDENTIAL_URL" style="font-size: 13px" target="_blank">
      <i class="fas fa-external-link-alt"></i> View Credential
    </a>
  </p>
</div>
```

**Certification Icons:**

- `fa-certificate` - General certification
- `fa-trophy` - Award
- `fa-star` - Milestone
- `fa-award` - Achievement
- `fab fa-aws` - AWS
- `fab fa-microsoft` - Microsoft
- `fab fa-google` - Google
- `fas fa-chart-bar` - Analytics

---

## 🎨 Advanced Customization

### Color Scheme

The portfolio uses a CSS-based gradient system. To change colors, modify these main colors:

```css
/* Primary Gradient Colors (in <style> section) */
--primary-cyan: #00eaff; /* Main cyan */
--primary-purple: #7a5cff; /* Secondary purple */
--primary-green: #00ffa6; /* Tertiary green */
--dark-bg: #050510; /* Background */
--text-primary: #fff; /* Primary text */
--text-secondary: #ccc; /* Secondary text */
--text-muted: #888; /* Muted text */
```

**Quick color changes:**
Find and replace in `<style>` section:

- `#00eaff` → Your primary color
- `#7a5cff` → Your secondary color
- `#00ffa6` → Your accent color
- `#050510` → Your background color

---

### Animations & Effects

**Disable animations for accessibility:**

```css
@prefers-reduced-motion: reduce {
  * {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

**Adjust animation speed:**

```css
/* Find animations with 0.3s, 0.6s, etc. and modify */
transition: all 0.5s ease; /* Change 0.5s to your preferred duration */
```

---

### Font Customization

```html
<!-- Change font in <head> -->
<!-- Current: Poppins -->
<link
  href="https://fonts.googleapis.com/css2?family=YOUR-FONT:wght@300;500;700&display=swap"
  rel="stylesheet"
/>

<!-- Update CSS -->
font-family: "YOUR-FONT", sans-serif;
```

**Alternative Font Pairings:**

- **Modern**: Inter + Roboto Mono
- **Professional**: Lato + IBM Plex Mono
- **Creative**: Raleway + Space Mono
- **Bold**: Montserrat + IBM Plex Mono

---

### Responsive Breakpoints

Current breakpoints (in media queries):

```css
@media (max-width: 768px) {
  /* Tablet & mobile adjustments */
}

@media (max-width: 480px) {
  /* Mobile-only adjustments (add if needed) */
}

@media (min-width: 1920px) {
  /* Large desktop adjustments (add if needed) */
}
```

---

## 🔗 Link Management

### Resume PDF

```html
<a href="YOUR_RESUME_URL">Download Resume</a>

<!-- Options:
  - Google Drive shared link
  - Dropbox shared link
  - Vercel blob storage
  - GitHub Pages with PDF
  - Firebase Storage
-->
```

### Live Project Demos

```html
<a href="LIVE_PROJECT_URL">Live Demo</a>

<!-- Deployment options:
  - Vercel (Recommended)
  - Netlify
  - GitHub Pages
  - AWS S3
  - Heroku
-->
```

### GitHub Repositories

```html
<a href="https://github.com/your-username/repo-name">GitHub</a>

<!-- Always link to specific projects, not just profile -->
```

---

## 📱 Mobile Optimization

### Test responsive design:

1. Open DevTools (F12)
2. Toggle device toolbar (Ctrl+Shift+M)
3. Test on multiple device sizes
4. Verify touch interactions work

### Common mobile issues:

- ✅ Overflow on small screens → Add `overflow-x: hidden`
- ✅ Text too small → Use `font-size: clamp()`
- ✅ Navigation hard to use → Increase button size
- ✅ Images not loading → Optimize file sizes

---

## ✅ Pre-Deployment Checklist

Before going live:

- [ ] All links are correct and working
- [ ] Profile photo is uploaded
- [ ] Contact information is current
- [ ] Resume download link works
- [ ] Social media links are correct
- [ ] Project demo links are live
- [ ] Certification links are verified
- [ ] No spelling/grammar errors
- [ ] Tested on mobile devices
- [ ] Tested in multiple browsers
- [ ] Page loads in <1 second
- [ ] No console errors in DevTools

---

## 🆘 Common Issues & Solutions

| Issue                | Solution                                |
| -------------------- | --------------------------------------- |
| Styling looks broken | Clear browser cache (Ctrl+Shift+Delete) |
| Images not showing   | Check file paths and image format       |
| Links not working    | Verify URLs include `https://`          |
| Mobile looks cramped | Check viewport meta tag in `<head>`     |
| Animations choppy    | Enable GPU acceleration in browser      |
| Fonts look different | Clear cache, check fallback fonts       |

---

## 📚 Additional Resources

- [FontAwesome Icon Library](https://fontawesome.com/icons)
- [Google Fonts](https://fonts.google.com/)
- [CSS Gradients](https://cssgradient.io/)
- [Web Design Best Practices](https://www.smashingmagazine.com/)
- [HTML/CSS Reference](https://developer.mozilla.org/)

---

## 💬 Need Help?

Having trouble customizing your portfolio?

1. **Check the main README** - Common questions answered
2. **Review DEPLOYMENT.md** - Deployment issues
3. **Inspect the HTML** - Comments explain each section
4. **Open DevTools** - Debug styling and JavaScript
5. **Google your error** - Most issues have solutions online

---

**Happy Customizing! 🚀**

Your personalized portfolio awaits!
