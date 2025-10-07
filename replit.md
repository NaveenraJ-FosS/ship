# Ship Audio E-commerce Website

## Overview

Ship Audio is a modern, responsive e-commerce website for selling premium headphones and audio accessories. The project features a clean, professional design with a black, red, and white color scheme inspired by contemporary audio brands. The website includes multiple pages (home, products, about, contact) with smooth animations, hover effects, and mobile-responsive layouts.

**Key Features:**
- Multi-page static website with product showcase
- Responsive design for mobile, tablet, and desktop
- Interactive UI elements (mobile navigation, loading animations, cart notifications)
- Contact form with client-side validation
- Product catalog with "Add to Cart" functionality

## Recent Changes

**October 7, 2025** - Completed full website implementation:
- Created all 4 pages (Home, Products, About, Contact) with complete content
- Implemented responsive design with black, red, and white color theme
- Added smooth animations and hover effects throughout
- Created product grid with 9 premium headphone products
- Implemented Add to Cart notification system
- Added working contact form with client-side validation
- Created chatbot placeholder button on all pages
- Set up workflow to serve website on port 5000
- All navigation links working correctly between pages

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Problem:** Create a modern, responsive e-commerce experience without complex frameworks.

**Solution:** Static HTML/CSS/JavaScript architecture with separate pages for each major section.

**Design Pattern:** Multi-page application (MPA) with shared navigation and styling components.

**Rationale:**
- Simplicity and ease of maintenance
- Fast loading times with no build process required
- Clear separation of concerns between pages
- Easy to host on static hosting platforms

**Structure:**
- `index.html` - Landing page with hero section and featured products
- `products.html` - Product catalog grid
- `about.html` - Brand story and mission
- `contact.html` - Contact form for customer inquiries
- `css/style.css` - Centralized styling with CSS custom properties
- `js/script.js` - Shared JavaScript functionality

### Styling Architecture

**Problem:** Maintain consistent theming across all pages while enabling responsive design.

**Solution:** CSS custom properties (CSS variables) combined with mobile-first responsive design.

**Key Decisions:**
- CSS variables for color scheme management (--primary-black, --primary-red, --primary-white)
- Flexible layouts using CSS Grid and Flexbox
- Media queries for responsive breakpoints
- Component-based class naming (e.g., `.product-card`, `.nav-menu`)

### Client-Side Interactions

**Problem:** Provide interactive features without backend infrastructure.

**Solution:** Vanilla JavaScript with event-driven functionality.

**Features Implemented:**
- Loading animation on page load
- Mobile hamburger menu toggle
- "Add to Cart" notification system
- Contact form validation and submission handling
- Smooth scrolling and transitions

### Django Backend (Partial Implementation)

**Problem:** Project includes Django boilerplate but lacks integration with frontend.

**Current State:** 
- Django project structure exists (`django_project/` directory)
- Standard Django configuration with admin, auth, sessions
- No custom apps or models defined
- No URL routing to serve the HTML pages
- Static files not configured for Django serving

**Gap:** The static HTML/CSS/JS frontend operates independently of the Django backend. No views, models, or templates integrate the two layers.

**Future Direction:** The architecture suggests eventual backend integration for:
- Product management via Django admin
- User authentication and cart persistence
- Order processing and payment handling
- Contact form backend processing

## External Dependencies

### Python/Django Stack
- **Django 5.0.1** - Web framework (configured but not actively used)
- Standard Django dependencies (installed via Django package)

### Frontend Technologies
- **HTML5** - Markup structure
- **CSS3** - Styling with custom properties, Grid, Flexbox
- **Vanilla JavaScript (ES6+)** - Client-side interactivity
- No external CSS frameworks or JavaScript libraries

### Environment Configuration
- **Replit Environment Variables:**
  - `REPLIT_DOMAINS` - Used for ALLOWED_HOSTS and CSRF_TRUSTED_ORIGINS
  - Configured for Replit deployment environment

### Static Assets
- Emoji icons used as placeholder product images (🎧, 🚢)
- No external image hosting or CDN dependencies
- Custom CSS animations and transitions

### Third-Party Services
- **None currently integrated** - No payment processors, analytics, or external APIs
- Contact form uses client-side alert, not email service

**Note:** The project is currently frontend-focused with Django infrastructure in place for future backend development. No database is actively used, though Django's default SQLite configuration is present.