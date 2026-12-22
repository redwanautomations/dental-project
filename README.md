# The Dental Booth - Website

A complete, production-ready website for **The Dental Booth** dental clinic in Aftabnagar, Dhaka, Bangladesh.

## Overview

This is a single-page website built with modern HTML5, CSS3, and vanilla JavaScript. It features:

- Responsive design for desktop, tablet, and mobile
- Sticky navigation with smooth scrolling
- Image gallery with lightbox
- WhatsApp and phone integration
- Google Maps integration
- SEO-friendly structure with structured data
- Fast loading with optimized images and lazy loading

## Project Structure

```
dental-booth-website/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styles and responsive design
├── js/
│   └── script.js       # JavaScript for interactivity
└── images/
    ├── logo.png        # Official clinic logo
    ├── favicon.svg     # Favicon
    ├── dr-fahad-ahmed.png  # Dr. Fahad Ahmed portrait
    ├── clinic-treatment-1.png  # Treatment photo 1
    └── clinic-treatment-2.png  # Treatment photo 2
```

## Features

### Sections
1. **Header/Navigation** - Sticky nav with logo, links, and WhatsApp button
2. **Hero** - Compelling headline with clinic imagery
3. **About** - Clinic introduction with key features
4. **Services** - Four service cards (General, Cosmetic, Kids, Emergency)
5. **Our Dentist** - Dr. Fahad Ahmed profile
6. **Gallery** - Clinic photos with lightbox
7. **Reviews** - Placeholder for Google Reviews integration
8. **Contact** - Address, phone, WhatsApp, hours, and map
9. **Footer** - Complete clinic information

### Design System
- **Colors:** Brand red (#C62828), warm white (#F1EDE6), golden yellow (#F5C21B), dark charcoal (#292522)
- **Typography:** Playfair Display (headings), Inter (body)
- **Layout:** Clean, editorial-style with generous whitespace

## Setup Instructions

### Option 1: Direct Opening
Simply open `index.html` in any modern web browser.

### Option 2: Local Server (Recommended)

**Using Python:**
```bash
cd dental-booth-website
python -m http.server 8000
```
Then visit: http://localhost:8000

**Using Node.js:**
```bash
cd dental-booth-website
npx serve
```

**Using PHP:**
```bash
cd dental-booth-website
php -S localhost:8000
```

## Customization

### Updating Content
- **Logo:** Replace `images/logo.png` with your logo
- **Photos:** Replace images in the `images/` folder
- **Contact Info:** Update phone, WhatsApp, and address in `index.html`
- **Colors:** Modify CSS variables in `css/styles.css` (`:root` section)
- **Fonts:** Update font links in `index.html` head

### Google Maps Integration
The embedded map uses Google Maps address search with the clinic's exact supplied name and address. Directions links use the supplied short link: https://maps.app.goo.gl/dvH8yURpbnhnjAeD8
For a specific place pin, replace the iframe `src` in the contact section of `index.html` with the embed code from Google Maps.

### Google Reviews Integration
The reviews section is currently a placeholder. To add genuine reviews:
1. Obtain a Google Places API key
2. Fetch reviews using the Places API
3. Display them in the reviews section
4. **Never expose API keys in frontend code** - use a backend proxy

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Images are optimized and lazy-loaded
- Minimal dependencies (no frameworks)
- Fast loading times
- SEO-friendly with structured data

## External Integrations

### Currently Active
- ✅ WhatsApp linking (wa.me)
- ✅ Telephone links (tel:)
- ✅ Google Maps directions link and address-based embedded map
- ✅ Google Fonts (Playfair Display, Inter)

### Requires Configuration
- ⏳ Google Reviews (requires Places API key and backend)

## Notes

- The website does not include appointment booking or forms (as requested)
- All images are from the actual clinic
- No fabricated reviews or credentials
- WhatsApp button uses neutral charcoal color (not bright green)

## License

© 2026 The Dental Booth. All rights reserved.
