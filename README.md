# DCS Website

A modern, responsive profile website for DCS Software Services Company built with HTML5, CSS3, and Bootstrap 5.

## Features

- **Responsive Design**: Fully responsive layout that works on all devices
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Bootstrap 5**: Built with the latest Bootstrap framework
- **Custom Animations**: AOS (Animate On Scroll) library for engaging animations
- **Brand Colors**: Uses company logo colors (#1D095E - deep indigo/purple)
- **Smooth Scrolling**: Enhanced navigation with smooth scroll effects
- **Interactive Elements**: Hover effects, animations, and dynamic content

## Sections

1. **Hero Section**: Eye-catching landing area with company branding
2. **About Us**: Company information and statistics
3. **Services**: Showcase of software services offered
4. **Why Choose Us**: Key differentiators and features
5. **Contact**: Contact form and company information
6. **Footer**: Social links and copyright information

## File Structure

```
DCS_WebsiteProfile/
├── index.html          # Main HTML file
├── css/
│   └── style.css      # Custom styles
├── js/
│   └── script.js      # Custom JavaScript
├── DCSLogo.svg        # Company logo
├── DCSLogoBlue.svg    # Alternative logo
└── README.md          # This file
```

## Technologies Used

- HTML5
- CSS3 (Custom Properties, Flexbox, Grid)
- JavaScript (ES6+)
- Bootstrap 5.3.0
- Font Awesome 6.4.0
- AOS (Animate On Scroll) 2.3.1
- Google Fonts (Poppins)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Customization

### Colors
The website uses CSS custom properties for easy color customization. Edit the `:root` variables in `css/style.css`:

```css
:root {
    --primary-color: #1D095E;
    --secondary-color: #2A1A7A;
    --accent-color: #4A3A9A;
    /* ... */
}
```

### Content
Update the content in `index.html` to match your company's information:
- Company description
- Services offered
- Contact information
- Statistics and numbers

### Logo
Replace `DCSLogo.svg` with your company logo, or update the logo path in the navigation section.

## Usage

1. Open `index.html` in a web browser
2. For development, use a local server (e.g., Live Server in VS Code)
3. Customize content, colors, and images as needed

## Contact Form

The contact form currently shows an alert on submission. To make it functional:
1. Connect it to a backend service
2. Use a service like Formspree, Netlify Forms, or similar
3. Implement your own form handling logic

## Performance

- Optimized images (use WebP format for better performance)
- Minified CSS and JS for production
- Lazy loading for images
- Efficient animations

## License

© 2024 DCS. All rights reserved.

