# Siraj Decorators Website

A modern, responsive website design for event infrastructure rental services, inspired by sirajdecorator.com.

## 🎨 Features

- **Fully Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI/UX** - Clean, professional design with smooth animations
- **Interactive Elements** - Mobile menu, scroll animations, contact form
- **Service Showcase** - Multiple service cards with hover effects
- **Pricing Section** - B2B wholesale pricing display
- **Gallery** - Portfolio showcase grid
- **Contact Form** - Functional contact form with validation
- **Smooth Scrolling** - Enhanced navigation experience
- **Scroll-to-Top Button** - Easy navigation back to top

## 📁 File Structure

```
jp2/
├── index.html          # Main HTML file
├── styles.css          # CSS styling and responsive design
├── script.js           # JavaScript for interactivity
└── README.md           # Documentation
```

## 🚀 Getting Started

### Option 1: Open Directly in Browser
Simply double-click the `index.html` file to open it in your default browser.

### Option 2: Use a Local Server (Recommended)
For better performance and testing, use a local server:

```bash
# Using Python 3
python3 -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js (http-server)
npx http-server

# Using PHP
php -S localhost:8000
```

Then open your browser and navigate to `http://localhost:8000`

## 🎯 Sections

1. **Header/Navigation** - Fixed header with dropdown menus
2. **Hero Section** - Eye-catching banner with call-to-action
3. **About Section** - Company information and overview
4. **Services Section** - 9 different service offerings
5. **Pricing Section** - B2B pricing cards
6. **Gallery Section** - Portfolio showcase
7. **CTA Section** - Prominent call-to-action
8. **Blog Section** - Content showcase
9. **Contact Section** - Contact information and form
10. **Footer** - Site links and information

## 🎨 Customization

### Colors
Edit the CSS variables in `styles.css`:

```css
:root {
    --primary-color: #d4af37;      /* Gold color */
    --primary-dark: #b8941f;       /* Darker gold */
    --secondary-color: #1a1a1a;    /* Dark background */
    --text-dark: #2c2c2c;          /* Dark text */
    --text-light: #666666;         /* Light text */
}
```

### Content
Edit the text content in `index.html`:
- Update company name, logo
- Modify service descriptions
- Change contact information
- Add your own images

### Adding Images
Replace the placeholder image sections with actual images:

```html
<!-- Replace placeholder -->
<div class="gallery__image">
    <span class="gallery__icon">📸</span>
    <p>Aluminium Hanger</p>
</div>

<!-- With actual image -->
<div class="gallery__image">
    <img src="path/to/your/image.jpg" alt="Aluminium Hanger">
</div>
```

## 📱 Responsive Breakpoints

- **Desktop**: > 968px
- **Tablet**: 768px - 968px
- **Mobile**: < 768px
- **Small Mobile**: < 480px

## ✨ Interactive Features

### Mobile Menu
- Hamburger menu for mobile devices
- Smooth slide-in animation
- Closes on link click

### Scroll Effects
- Active link highlighting on scroll
- Scroll reveal animations
- Header shadow on scroll
- Scroll-to-top button

### Contact Form
- Form validation
- Success notification
- Auto-reset after submission

### Animations
- Fade-in on page load
- Scroll-triggered animations
- Hover effects on cards
- Smooth transitions

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with Flexbox and Grid
- **JavaScript** - Vanilla JS for interactivity
- **Google Fonts** - Poppins font family

## 📦 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Opera (latest)

## 🔧 To-Do / Future Enhancements

- [ ] Add actual product images
- [ ] Integrate backend for contact form
- [ ] Add image lightbox for gallery
- [ ] Implement testimonials slider
- [ ] Add blog functionality
- [ ] SEO optimization
- [ ] Performance optimization
- [ ] Analytics integration

## 📝 Notes

### Adding Real Images
Create an `images` folder and add your images:

```
jp2/
├── images/
│   ├── logo.png
│   ├── hero-bg.jpg
│   ├── services/
│   │   ├── aluminium-hanger.jpg
│   │   ├── german-hanger.jpg
│   │   └── ...
│   └── gallery/
│       ├── image1.jpg
│       ├── image2.jpg
│       └── ...
```

Then update the HTML to reference these images.

### Contact Form Integration
The contact form currently shows a success message. To make it functional:

1. Set up a backend (PHP, Node.js, etc.)
2. Update the form action in `index.html`
3. Modify the submit handler in `script.js`

Example with FormSpree:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

### Performance Tips
- Compress images before uploading
- Use lazy loading for images (already implemented)
- Minify CSS and JS for production
- Enable browser caching
- Use a CDN for static assets

## 📞 Support

For questions or issues, please contact:
- Email: siraj.decorators786@gmail.com
- Phone: 9823996786 / 9922666786

## 📄 License

This is a custom website design. All rights reserved.

---

**Created for Siraj Decorators** - Premium Event Infrastructure Solutions

