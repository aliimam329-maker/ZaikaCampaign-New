# Deployment Guide - Zaika Palace Campaign Website

## Quick Start

This website is ready to deploy to GitHub, Netlify, Vercel, or any static hosting platform.

---

## 📦 GitHub Pages (Free & Recommended)

### Step 1: Create a GitHub Repository
```bash
# Visit github.com and create a new repository
# Name: zaika-palace-campaign
# Description: Eid Al Adha Marketing Campaign 2026
# Make it public
```

### Step 2: Clone and Add Files
```bash
git clone https://github.com/YOUR-USERNAME/zaika-palace-campaign.git
cd zaika-palace-campaign

# Copy these files into the directory:
# - index.html
# - README.md
# - .gitignore
# - (Optional) DEPLOYMENT.md
```

### Step 3: Push to GitHub
```bash
git add .
git commit -m "Initial campaign website"
git push origin main
```

### Step 4: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click **Settings** → **Pages**
3. Under "Build and deployment":
   - Source: Select "Deploy from a branch"
   - Branch: Select `main` → `/ (root)`
4. Click **Save**
5. Wait ~1-2 minutes
6. Your site will be live at: `https://YOUR-USERNAME.github.io/zaika-palace-campaign/`

---

## 🚀 Netlify (Recommended for Automatic Deploys)

### Option A: Using Git (Recommended)

1. **Push to GitHub** (follow steps above)
2. **Go to netlify.com** and sign up with GitHub
3. **Click "New site from Git"**
4. **Select your GitHub repository**
5. Build settings:
   - Build command: (leave empty)
   - Publish directory: `.` (root)
6. **Deploy!**
7. Your site will be at: `https://your-site-name.netlify.app`

### Option B: Direct Upload

```bash
npm install -g netlify-cli
netlify deploy --prod
```

---

## ⚡ Vercel (Alternative)

```bash
npm install -g vercel
vercel --prod
```

---

## 🖥️ Local Development

### Python 3
```bash
python -m http.server 8000
# Visit http://localhost:8000
```

### Python 2
```bash
python -m SimpleHTTPServer 8000
# Visit http://localhost:8000
```

### Node.js
```bash
npm install -g http-server
http-server
# Visit http://localhost:8080
```

---

## 📝 Updating the Website

### To Update Content:

1. Edit `index.html` locally
2. Test changes with local server
3. Push to GitHub:
```bash
git add .
git commit -m "Update campaign details"
git push origin main
```
4. Changes deploy automatically (usually within 1 minute)

### To Update Documentation:

1. Edit `README.md`
2. Push to GitHub
3. GitHub will display it on your repository page

---

## 🔗 Custom Domain (Optional)

### For GitHub Pages:
1. Register a domain (GoDaddy, Namecheap, etc.)
2. Point DNS to GitHub:
   - Add A records for: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - Or add CNAME: your-domain.com → YOUR-USERNAME.github.io
3. Go to repository Settings → Pages
4. Add your domain

### For Netlify:
1. Go to Site Settings → Domain Management
2. Add custom domain
3. Netlify will guide you through DNS setup

---

## 🔍 SEO Optimization

Update these in `index.html` for better search visibility:

```html
<meta name="description" content="Zaika Palace Eid Al Adha 2026 Social Media Marketing Campaign">
<meta name="keywords" content="zaika palace, eid marketing, campaign, riyadh restaurant">
<meta name="author" content="Zaika Palace">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

---

## 📊 Tracking Setup

### Google Analytics (Optional)
Add to end of `<body>` tag:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

---

## ✅ Testing Checklist

Before going live:

- [ ] All charts load correctly
- [ ] Navigation links work (smooth scroll)
- [ ] Tables display properly
- [ ] Mobile responsive on phones
- [ ] Mobile responsive on tablets
- [ ] All images load
- [ ] No console errors
- [ ] Links to external resources work
- [ ] All buttons clickable
- [ ] Video plays if embedded
- [ ] Page loads in <3 seconds
- [ ] Footer displays correctly

---

## 🆘 Troubleshooting

### Issue: Page shows 404 on GitHub Pages
**Solution**: 
- Make sure repository is PUBLIC
- File must be named `index.html`
- Enable Pages in Settings
- Wait 1-2 minutes for deployment

### Issue: Charts not displaying
**Solution**:
- Check browser console for errors
- Ensure Chart.js CDN link works
- Try different browser
- Clear browser cache (Ctrl+Shift+Delete)

### Issue: Slow loading
**Solution**:
- Check internet connection
- Minimize image file sizes
- Use CDN for libraries (already done)
- Enable gzip compression on server

### Issue: Styling looks wrong
**Solution**:
- Clear browser cache
- Try different browser
- Check CSS media queries for mobile
- Inspect element (F12) for errors

---

## 📱 Mobile Optimization

The website is fully responsive. Test on:
- iPhone (375px width)
- iPad (768px width)
- Android phones (360px width)
- Large desktops (1920px width)

All breakpoints are already configured in CSS.

---

## 🔐 Security Notes

✓ This is a static website - no backend, no data storage  
✓ All data is client-side only  
✓ HTTPS is automatic on GitHub Pages & Netlify  
✓ No sensitive information is stored  

---

## 📞 Support

For issues:
1. Check the troubleshooting section above
2. Review browser console (F12)
3. Test on different browser
4. Clear cache and cookies
5. Contact your hosting provider

---

## 📊 Performance Metrics

Expected performance:
- Page Load: < 2 seconds
- Chart Rendering: < 1 second
- Mobile Load: < 3 seconds
- Lighthouse Score: 90+

---

## ✨ Next Steps

1. Deploy to GitHub Pages or Netlify
2. Test on desktop, tablet, mobile
3. Share link with stakeholders
4. Monitor analytics
5. Update campaign progress in real-time
6. Archive for future reference

---

**Ready to deploy?** Follow the Quick Start section above!

Good luck with your Eid Al Adha campaign! 🎉
