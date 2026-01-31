# Portfolio Website - Muhamed Ashraf A

A modern, professional portfolio website showcasing skills, projects, and experience as a Computer Science Engineering student and Web Developer.

## 🌟 Features

- **Modern Design**: Premium dark theme with glassmorphism effects
- **Smooth Animations**: Scroll-triggered animations and typing effects
- **Fully Responsive**: Mobile-first design that works on all devices
- **Performance Optimized**: Pure HTML/CSS/JavaScript for fast loading
- **SEO Friendly**: Semantic HTML and proper meta tags
- **Accessible**: ARIA labels and keyboard navigation support

## 🎨 Design Highlights

- **Color Palette**: Vibrant indigo and purple gradients
- **Typography**: Outfit for headings, Inter for body text
- **Effects**: Glassmorphism cards, animated gradient backgrounds
- **Icons**: Font Awesome 6.5.1
- **Animations**: Fade-in on scroll, hover effects, typing animation

## 📁 File Structure

```
portfolio/
├── index.html          # Main HTML structure
├── styles.css          # Complete design system and styling
├── script.js           # Interactive functionality
└── README.md           # This file
```

## 🚀 Quick Start

### Local Development

1. **Clone or download the repository**
   ```bash
   cd portfolio
   ```

2. **Open in browser**
   - Simply double-click `index.html`
   - Or use a local server:
     ```bash
     # Python 3
     python -m http.server 8000
     
     # Node.js
     npx http-server
     ```

3. **View in browser**
   - Open `http://localhost:8000` (or just open the HTML file directly)

## 🌐 Deployment

### GitHub Pages

1. Create a new repository on GitHub
2. Push your portfolio files:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/portfolio.git
   git push -u origin main
   ```
3. Go to repository Settings → Pages
4. Select `main` branch as source
5. Your site will be live at `https://yourusername.github.io/portfolio`

### Netlify

1. Go to [netlify.com](https://www.netlify.com/)
2. Drag and drop the `portfolio` folder
3. Your site will be live instantly with a custom URL
4. Optional: Configure custom domain in settings

### Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Navigate to portfolio folder
3. Run: `vercel`
4. Follow the prompts
5. Your site will be deployed with automatic HTTPS

## 🎯 Sections Overview

1. **Hero Section** - Eye-catching introduction with typing animation
2. **About Me** - Professional summary and key statistics
3. **Skills** - Categorized technical and soft skills with progress bars
4. **Projects** - Featured projects with descriptions and tech stacks
5. **Experience** - Work experience timeline
6. **Education** - Academic background and achievements
7. **Languages** - Language proficiency levels
8. **Contact** - Email and LinkedIn connection options
9. **Footer** - Quick links and copyright

## 🛠️ Customization Guide

### Update Personal Information

1. **Edit `index.html`**:
   - Update name, email, location in relevant sections
   - Add project details, descriptions, and links
   - Update LinkedIn profile URL

2. **Modify Colors** in `styles.css`:
   ```css
   :root {
       --primary: #6366f1;        /* Change primary color */
       --secondary: #8b5cf6;      /* Change secondary color */
       --accent: #ec4899;         /* Change accent color */
   }
   ```

3. **Add Project Screenshots**:
   - Replace `.project-image-placeholder` with actual images
   - Add images to an `assets/` or `images/` folder
   - Update the HTML:
     ```html
     <div class="project-image">
         <img src="images/project1.jpg" alt="Project Name">
     </div>
     ```

4. **Update Skills**:
   - Modify skill tags in the Skills section
   - Adjust progress bar percentages in HTML (`data-width` attribute)

5. **Add Resume Download**:
   - Create a `resume.pdf` file
   - Update the "Download CV" button href:
     ```html
     <a href="resume.pdf" download class="btn btn-primary">
     ```

### Advanced Customization

- **Add More Animations**: Explore CSS animations in `styles.css`
- **Add Contact Form**: Integrate with FormSpree, Netlify Forms, or EmailJS
- **Add Blog Section**: Create additional sections following existing patterns
- **Add Analytics**: Insert Google Analytics or Plausible tracking code

## 📱 Responsive Breakpoints

- **Mobile**: < 768px (single column layout)
- **Tablet**: 768px - 1024px (adjusted spacing)
- **Desktop**: > 1024px (full multi-column layouts)

## 🔧 Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with custom properties
- **JavaScript (ES6+)** - Interactive functionality
- **Font Awesome** - Icons
- **Google Fonts** - Typography (Outfit, Inter, JetBrains Mono)

## ⚡ Performance

- No build process required
- Minimal external dependencies
- Optimized animations using CSS transforms
- Intersection Observer for efficient scroll animations
- Fast loading on 3G networks

## 🎓 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Android)

## 📝 License

This project is open source and available for personal and commercial use.

## 🤝 Support

For questions or suggestions:
- Email: ashrafajath@gmail.com
- LinkedIn: [Muhamed Ashraf A](https://www.linkedin.com/in/muhamed-ashraf-a-2b803b297)

---

**Made with ❤️ and passion by Muhamed Ashraf A**
