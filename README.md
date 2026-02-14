# 🎓 Learner Hub - Professional Blog Website

**Everything I Know** - A premium blog website by Rajesh M

---

## 📋 Project Structure

```
learner-hub/
├── index.html              # Home page
├── about.html              # About page
├── blog.html               # Blog listing page
├── projects.html           # Projects & tools showcase
├── contact.html            # Contact page
├── css/
│   └── style.css          # Main stylesheet (Elegant Dark/Gold theme)
├── js/
│   └── script.js          # JavaScript functionality
├── assets/
│   └── images/            # Image assets (create this folder)
│       ├── logo.png       # Your logo (optional)
│       ├── profile-pic.jpg # Your profile picture
│       ├── blog-1.jpg to blog-6.jpg # Blog post images
│       └── blog-placeholder-1.jpg to 3.jpg
└── README.md              # This file
```

---

## 🚀 Quick Start

### 1. Create GitHub Repository

1. Go to [GitHub.com](https://github.com) and create a new repository
2. Name it something like `learner-hub` or `rajesh-blog`
3. Keep it **public** for GitHub Pages to work

### 2. Upload Files

**Option A: Using GitHub Website**
1. Click "Add file" → "Upload files"
2. Drag all your files maintaining the folder structure
3. Commit changes

**Option B: Using Git Command Line**
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/REPO-NAME.git
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to repository **Settings**
2. Click **Pages** (in left sidebar)
3. Under "Source", select **main** branch
4. Click **Save**
5. Wait 1-2 minutes for deployment

### 4. Access Your Website

Your site will be live at:
```
https://YOUR-USERNAME.github.io/REPO-NAME/
```

Example: `https://rajesh-m.github.io/learner-hub/`

---

## 📸 Adding Images

### Profile Picture
1. Create folder: `assets/images/`
2. Add your photo as `profile-pic.jpg` (recommended: 400x400px)
3. If you don't add one, a placeholder will show

### Logo (Optional)
1. Add as `assets/images/logo.png`
2. Currently using emoji 🎓 as logo
3. To use custom logo, update the HTML in all pages

### Blog Post Images
Add images named:
- `blog-1.jpg` to `blog-6.jpg` (recommended: 800x500px)
- `blog-placeholder-1.jpg` to `blog-placeholder-3.jpg`

Or let the placeholder images load automatically.

---

## 🎨 Website Features

### ✨ What's Included
- ✅ Fully responsive design (mobile, tablet, desktop)
- ✅ Elegant Dark/Gold premium theme
- ✅ Blog post filtering by category
- ✅ Contact form with validation
- ✅ Newsletter subscription
- ✅ Projects showcase
- ✅ Services section
- ✅ Smooth scrolling
- ✅ Mobile navigation menu
- ✅ SEO optimized
- ✅ Fast loading
- ✅ Print-friendly

### 📱 Pages
1. **Home** - Hero section, featured topics, latest posts
2. **About** - Your bio, skills, values
3. **Blog** - All blog posts with category filters
4. **Projects** - Your tools and projects
5. **Contact** - Contact form and social links

---

## 🛠️ Customization

### Change Colors
Edit `css/style.css`, line 7-18:
```css
:root {
    --primary-dark: #0a0a0a;      /* Main dark background */
    --secondary-dark: #1a1a2e;    /* Card backgrounds */
    --accent-gold: #d4af37;       /* Gold accent color */
    /* ... other colors */
}
```

### Add Blog Posts
1. Open `blog.html`
2. Copy a `<article class="blog-card">` block
3. Update:
   - Image source
   - Category
   - Title
   - Description
   - Date

### Update Social Links
Replace Instagram handle and email in all HTML files:
- Instagram: `https://instagram.com/rajesh_.19._`
- Email: `rajesh19001@proton.me`

---

## 📝 Adding Your First Blog Post

### Step 1: Create Blog Post File
Create a new HTML file: `blog-post-1.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Blog Post Title - Learner Hub</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <!-- Copy navigation from index.html -->
    
    <article class="blog-post">
        <div class="container">
            <h1>Your Blog Post Title</h1>
            <div class="post-meta">
                <span>February 13, 2026</span>
                <span>5 min read</span>
            </div>
            
            <div class="post-content">
                <!-- Your blog post content here -->
                <p>Write your blog post content...</p>
            </div>
        </div>
    </article>
    
    <!-- Copy footer from index.html -->
</body>
</html>
```

### Step 2: Link to Blog Post
In `blog.html`, update the blog card link:
```html
<a href="blog-post-1.html" class="blog-link">Read More</a>
```

---

## 🌐 Alternative Hosting Methods

### Method 1: GitHub Pages (Recommended)
- Free
- Custom domain support
- SSL certificate included
- URL: `username.github.io/repo-name`

### Method 2: Netlify
1. Go to [netlify.com](https://netlify.com)
2. Drag & drop your folder
3. Get instant URL

### Method 3: Vercel
1. Go to [vercel.com](https://vercel.com)
2. Import from GitHub
3. Auto-deploy on updates

### Method 4: HTMLPreview (Instant, No Setup)
```
https://htmlpreview.github.io/?https://github.com/USERNAME/REPO/blob/main/index.html
```

---

## 📧 Contact Form Setup

Currently, the contact form shows a success message but doesn't send emails.

### To Enable Email Sending:

**Option 1: FormSpree** (Easiest)
1. Go to [formspree.io](https://formspree.io)
2. Get your form endpoint
3. Update `contact.html`:
```html
<form action="https://formspree.io/f/YOUR_ID" method="POST">
```

**Option 2: EmailJS** (Free)
1. Sign up at [emailjs.com](https://emailjs.com)
2. Follow their setup guide
3. Add their script to `contact.html`

**Option 3: Backend Service**
Set up a backend (Node.js, Python, PHP) to handle form submissions

---

## 🔧 Technical Details

### Technologies Used
- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS Grid & Flexbox
- **Vanilla JavaScript** - No frameworks, fast loading
- **Font Awesome** - Icon library (loaded from CDN)

### Browser Support
- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers

### Performance
- Lightweight (< 100KB total)
- Fast loading
- Optimized images (when using proper sizes)
- Minimal external dependencies

---

## 📱 Mobile Responsiveness

The site is fully responsive with breakpoints at:
- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: < 768px

Test on:
- Chrome DevTools (F12 → Toggle Device Toolbar)
- Real devices
- [Responsive Design Checker](https://responsivedesignchecker.com/)

---

## 🎯 SEO Tips

### Add to Each Page:
1. Unique `<title>` tags
2. Meta descriptions
3. Open Graph tags for social sharing:
```html
<meta property="og:title" content="Learner Hub">
<meta property="og:description" content="Everything I know">
<meta property="og:image" content="URL_TO_IMAGE">
```

### Submit to Google
1. Go to [Google Search Console](https://search.google.com/search-console)
2. Add your property
3. Submit sitemap (create `sitemap.xml`)

---

## 🐛 Troubleshooting

### Images Not Loading
- Check file paths are correct
- Images should be in `assets/images/`
- File names are case-sensitive on GitHub

### CSS Not Applied
- Check `css/style.css` path
- Clear browser cache (Ctrl+F5)

### GitHub Pages Not Working
- Wait 5-10 minutes after enabling
- Check branch is set to `main`
- Repository must be public

### Mobile Menu Not Working
- Check `js/script.js` is loaded
- Check browser console for errors

---

## 🚀 Future Enhancements

### Planned Features
- [ ] Search functionality
- [ ] Blog post comments
- [ ] Dark/Light mode toggle
- [ ] Multi-language support
- [ ] RSS feed
- [ ] Analytics integration
- [ ] Progressive Web App (PWA)

---

## 📄 License

This website template is free to use for personal and educational purposes.

**Created by:** Rajesh M  
**Email:** rajesh19001@proton.me  
**Instagram:** [@rajesh_.19._](https://instagram.com/rajesh_.19._)

---

## 🇮🇳 India First

*Making India great through technology and innovation*

---

## 💡 Need Help?

If you need help setting up or customizing your website:

1. Check this README first
2. Google the specific issue
3. Contact me via email or Instagram
4. Check GitHub Issues/Discussions

---

**Happy Blogging! 🎉**

---

*Last Updated: February 13, 2026*
