# Overview

This is an Arabic-language e-commerce website for electronics called "الأشراف" (Al-Ashraf). It's a client-side web application built with vanilla HTML, CSS, and JavaScript, featuring a modern, responsive interface for browsing and purchasing electronic devices. The application includes a shopping cart system, wishlist functionality, product comparison, search capabilities, user authentication, and product reviews/ratings.

**Project Status**: Ready for deployment to GitHub Pages. All files are organized and tested.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture

**Technology Stack**: Pure HTML5, CSS3, and vanilla JavaScript without any frameworks or build tools.

**Rationale**: This approach keeps the application lightweight, eliminates build complexity, and makes it easy to deploy on any static web server. The trade-off is manual DOM manipulation and lack of component reusability, but for a small-to-medium e-commerce site, this provides fast initial load times and simplicity.

**Key Design Patterns**:
- **State Management**: Global JavaScript objects (`currentUser`, `cart`, `wishlist`, `compareList`) manage application state in memory
- **Event-Driven Architecture**: User interactions trigger event handlers that update state and re-render relevant DOM elements
- **Modular CSS**: Separate styling concerns using class-based selectors with BEM-like naming conventions

**UI Components**:
- Sticky header with logo, navigation, search bar, and user profile/cart icons
- Product catalog with filtering, sorting, and search
- Shopping cart with quantity management
- Wishlist for saved items
- Product comparison feature
- User authentication modals
- Product detail views with image galleries
- Rating and review system

## Data Management

**Client-Side Data Storage**: All data is stored in JavaScript arrays and objects in memory.

**Product Database**: Hard-coded product objects in `script.js` containing:
- Product metadata (id, name, brand, category)
- Pricing information (current price, original price)
- Rating and review counts
- Image URLs (placeholder images from placehold.co)
- Detailed descriptions and specifications
- Features list

**User Session Management**: 
- User authentication state stored in `currentUser` variable
- No persistent storage implementation (data resets on page reload)
- Session management could be enhanced with localStorage/sessionStorage

**Limitations**: No backend means no persistent data storage, real inventory management, or secure payment processing. This is a prototype/demo application.

## Styling and Responsiveness

**CSS Architecture**:
- Custom CSS using CSS Grid and Flexbox for layouts
- Linear gradients for modern visual effects
- Box shadows and transitions for depth and interactivity
- Sticky positioning for header navigation

**Responsive Design**: Mobile-first approach with media queries to adapt layout for different screen sizes.

**Typography**: Uses "Tajawal" Google Font optimized for Arabic text rendering.

**Icons**: Font Awesome 6.4.0 CDN for consistent iconography.

## Internationalization

**Language**: Entire interface is in Arabic (RTL - Right-to-Left).

**Direction Handling**: HTML `dir="rtl"` attribute ensures proper text flow and layout mirroring for Arabic language support.

# External Dependencies

## Third-Party Services

**Google Fonts**: 
- Font: Tajawal (weights: 300, 400, 500, 600, 700, 800)
- Purpose: Arabic typography
- CDN: `fonts.googleapis.com`

**Font Awesome**:
- Version: 6.4.0
- Purpose: UI icons (cart, heart, search, user profile, etc.)
- CDN: `cdnjs.cloudflare.com`

**Placeholder Images**:
- Service: placehold.co
- Purpose: Product placeholder images during development
- Note: Should be replaced with actual product images in production

## Project Structure

```
.
├── index.html          # Main HTML file (all HTML structure)
├── styles.css          # All CSS styles (separated from HTML)
├── script.js           # All JavaScript code (separated from HTML)
├── README.md           # Documentation in Arabic with GitHub Pages deployment instructions
├── replit.md           # Project architecture and technical documentation
├── .gitignore          # Git ignore patterns
└── attached_assets/    # Original source files (can be removed before deployment)
```

## Development Server Options

The application can be served using:
- Python's built-in HTTP server (`python -m http.server 5000`)
- Node.js http-server package
- VS Code Live Server extension
- Any static file web server

No build process, compilation, or transpilation required.

**Current Workflow**: Python HTTP server running on port 5000.

## Future Integration Considerations

**Payment Gateway**: Not currently implemented. Would require backend integration with services like Stripe, PayPal, or regional payment processors.

**Database**: No database currently. Future implementation could use:
- Backend with REST API (Node.js/Express, Python/Flask, etc.)
- Database system (PostgreSQL, MongoDB) for persistent storage
- Cloud storage for product images

**Authentication**: Currently mock authentication. Production would need:
- Backend authentication service
- JWT or session-based auth
- Secure password hashing
- OAuth integration options

**Search**: Client-side filtering only. Production could benefit from:
- Search engine integration (Algolia, Elasticsearch)
- Better performance for large product catalogs

# Recent Changes

## October 10, 2025 - Project Organization for GitHub Pages

- **File Structure**: Separated single HTML file into modular structure:
  - Extracted all CSS to `styles.css` (2074 lines)
  - Extracted all JavaScript to `script.js` (2057 lines)
  - Created clean `index.html` with proper links to external files
- **Documentation**: Created comprehensive `README.md` in Arabic with:
  - Project features and overview
  - Local development instructions
  - Complete GitHub Pages deployment guide
  - Project structure documentation
- **Version Control**: Added `.gitignore` file for common temporary files
- **Testing**: Verified all functionality works correctly with separated files
- **Server**: Configured Python HTTP server workflow for local testing

The project is now ready for deployment to GitHub Pages without any code modifications.