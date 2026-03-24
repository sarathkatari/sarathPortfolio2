# Portfolio Website

A modern, responsive portfolio website template that you can customize with your own information.

## 🚀 Quick Start

Simply open the `index.html` file in your web browser to view your portfolio.

## 📝 How to Customize

### 1. **Personal Information**
Open `index.html` and replace the placeholder text with your information:

- **Your Name**: Replace "K Sarath Kumar" with your full name (if different)
- **Professional Title**: Update your job title/role
- **Location**: Your city and country
- **Email**: Your email address
- **Phone**: Your contact number

### 2. **About Section**
Update the about section with:
- Your professional summary
- Your background and expertise
- Your hobbies and interests
- Download link for your resume

### 3. **Skills**
Customize the skills section:
- Add your technical skills (programming languages, frameworks, tools)
- Add your professional skills (leadership, communication, etc.)
- Adjust skill proficiency percentages in the progress bars

### 4. **Projects**
Add your projects:
- Project title
- Project description
- Technologies used
- Links to live project and source code
- Replace placeholder images with actual project screenshots

### 5. **Work Experience**
Update your work history:
- Job titles
- Company names
- Date ranges
- Key responsibilities and achievements

### 6. **Social Links**
Update all social media links:
- GitHub
- LinkedIn
- Twitter
- Instagram (or other platforms)

### 7. **Colors (Optional)**
To change the color scheme, edit the CSS variables in `styles.css`:

```css
:root {
    --primary-color: #6366f1;      /* Main brand color */
    --secondary-color: #8b5cf6;    /* Secondary color */
    --dark-color: #1e293b;         /* Dark text/background */
    --light-color: #f8fafc;        /* Light background */
}
```

## 🎨 Features

- ✅ Fully responsive design
- ✅ Modern gradient styling
- ✅ Smooth scrolling navigation
- ✅ Animated sections on scroll
- ✅ Interactive skill bars
- ✅ Counter animations for statistics
- ✅ Contact form with validation
- ✅ Mobile-friendly hamburger menu
- ✅ Professional timeline for experience
- ✅ Clean and modern UI/UX

## 📁 File Structure

```
portfolio/
├── index.html          # Main HTML file with all content
├── styles.css          # All styling and responsive design
├── script.js           # Interactive features and animations
└── README.md           # This file
```

## 🛠️ Customization Tips

### Adding Images
Replace the placeholder image divs with actual `<img>` tags:

```html
<!-- Instead of -->
<div class="placeholder-image">Your Photo Here</div>

<!-- Use -->
<img src="your-photo.jpg" alt="Your Name" style="width: 100%; height: 100%; object-fit: cover; border-radius: 50%;">
```

### Adding More Projects
Copy a `.project-card` div and paste it in the projects section with your new project details.

### Changing Content
All content is clearly marked with comments. Look for sections like:
- `<!-- Hero Section -->`
- `<!-- About Section -->`
- `<!-- Skills Section -->`
- etc.

## 🌐 Deployment

### Option 1: GitHub Pages (Free)
1. Create a GitHub repository
2. Upload your portfolio files
3. Go to Settings > Pages
4. Select your branch and save

### Option 2: Netlify (Free)
1. Drag and drop your portfolio folder to Netlify
2. It will be deployed instantly

### Option 3: Local Hosting
Simply open `index.html` in any web browser

## 📱 Browser Compatibility

This portfolio works on all modern browsers:
- Chrome
- Firefox
- Safari
- Edge
- Opera

## 💡 Additional Customizations

### Add a Blog Section
Create a new section after projects for blog posts or articles.

### Add Testimonials
Include a testimonials section with quotes from clients or colleagues.

### Add Certifications
Create a section to showcase your certifications and achievements.

### Dark Mode
Implement a dark/light theme toggle switch.

## 🤝 Support

If you need help customizing your portfolio, feel free to reach out or consult web development resources.

## 📄 License

This template is free to use and modify for personal and commercial purposes.

---

**Happy building your portfolio! 🎉**
