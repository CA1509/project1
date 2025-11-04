# Restaurant Website

A modern, responsive restaurant website built with HTML, CSS, and JavaScript. Features a hero section with floating navigation, menu grid, video section, booking form, and footer.

## Features

### 🎨 Design
- **Hero Section**: Full-width background image with floating navigation bar
- **Menu Section**: Interactive food grid with category navigation
- **Video Section**: Local and YouTube video integration
- **Booking Section**: Comprehensive reservation form
- **Footer**: Dark theme with contact info and social media links

### 📱 Responsive Design
- **Desktop (≥1024px)**: Full layout with floating navigation
- **Tablet (768-1023px)**: Adapted layout with mobile navigation
- **Mobile (≤767px)**: Single column layout with hamburger menu

### 🎯 Interactive Features
- Smooth scrolling navigation
- Hover effects on food cards and buttons
- Form validation with real-time feedback
- Mobile hamburger menu
- Lazy loading for images
- Notification system

## File Structure

```
Website development/
├── index.html          # Main HTML structure
├── styles.css          # All CSS styling
├── script.js           # JavaScript functionality
└── README.md           # This documentation
```

## Required Images

To fully display the website, you'll need these image files in the same directory:

### Background Images
- `anh1.jpg` - Hero section background
- `anh2.jpg` - Navigation bar background texture
- `anh3.jpg` - Booking section background

### Food Images
- `food1.jpg` through `food6.jpg` - Menu item images

### Other Assets
- `logo.png` - Restaurant logo for footer
- `video.mov` - Local promotional video

## Typography

The website uses two main fonts:
- **Bellefair**: For headings and titles
- **Special Gothic**: For body text, navigation, and buttons

## Color Palette

- **Primary Gold**: #DAA520
- **Deep Red**: #8B0000
- **Dark Text**: #1A1A1A
- **Green Accent**: #004B3C
- **Background**: #FAF8F4
- **Footer Dark**: #1F1F1F

## Navigation Structure

### Desktop Navigation
- Home
- About
- Menu
- Ordering
- Contact Us
- Cart & Search icons
- "Reserve a Table" CTA button

### Mobile Navigation
- Hamburger menu with slide-out drawer
- All navigation links
- CTA button included in mobile menu

## Menu Section Features

### Category Navigation
- Appetizers
- Grilled Dishes
- Rolls & Steamed
- Stir-fried
- Vegetables & Salad
- Hotpot & Extras
- "VIEW ALL" button

### Food Cards
- 2×3 grid on desktop
- 2×3 grid on tablet
- Single column on mobile
- Hover effects with shadow and transform
- Order and Detail buttons with interactions

## Booking Form Fields

### Required Fields (*)
- Full Name
- Mobile Phone
- Date of Birth
- Gender (Male/Female/Prefer not to say)
- Area (London Road/Central Entrance)
- Reservation Date
- Time (Hour and Minute dropdowns)
- Party Size

### Optional Fields
- Email
- Message/Special Requests

### Form Features
- Real-time validation
- Error messages with red styling
- Success confirmation
- Responsive layout

## Video Section

### Left Column
- Local video (`video.mov`)
- Caption: "first impression"
- Clickable link

### Right Column
- YouTube embed
- Caption: "know more about us"
- Opens in new tab

## Footer Features

### Left Column (65%)
- Restaurant logo
- "Contact Information" heading
- Address, phone, email, website

### Right Column (35%)
- Social media icons (Facebook, Instagram, YouTube, TikTok)
- Hover effects with gold glow
- Copyright notice

## JavaScript Functionality

### Core Features
- Lazy loading for images
- Smooth scrolling navigation
- Mobile menu toggle
- Form validation
- Interactive hover effects
- Notification system

### Mobile Menu
- Hamburger button with animation
- Slide-out drawer
- Touch-friendly navigation
- Auto-close on link click

### Form Validation
- Required field checking
- Email format validation
- Phone number validation
- Real-time error display
- Success confirmation

## Browser Support

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile browsers (iOS Safari, Chrome Mobile)
- Responsive design for all screen sizes
- Accessibility features (ARIA labels, focus states)

## Performance Features

- Lazy loading for images
- Optimized CSS with efficient selectors
- Debounced scroll and resize events
- Minimal JavaScript footprint
- CSS transitions for smooth animations

## Accessibility

- ARIA labels for interactive elements
- Keyboard navigation support
- Focus indicators
- High contrast text
- Screen reader friendly
- Reduced motion support

## Usage Instructions

1. **Setup**: Place all required image files in the same directory as the HTML file
2. **Open**: Open `index.html` in a web browser
3. **Navigation**: Use the floating navigation or mobile menu to navigate
4. **Menu**: Browse food categories and items
5. **Booking**: Fill out the reservation form
6. **Videos**: Watch promotional content
7. **Contact**: View contact information in the footer

## Customization

### Colors
Edit the CSS custom properties in `styles.css` to change the color scheme.

### Content
Update the HTML content in `index.html` to match your restaurant's information.

### Images
Replace the placeholder image filenames with your actual image files.

### Form Fields
Modify the booking form fields in the HTML and update the JavaScript validation accordingly.

## Development Notes

- All CSS is contained in a single file for easy maintenance
- JavaScript is modular with separate functions for each feature
- Responsive design uses CSS Grid and Flexbox
- Hover effects use CSS transitions for smooth animations
- Form validation provides immediate user feedback

## Future Enhancements

- Backend integration for form submission
- Shopping cart functionality
- User authentication
- Online ordering system
- Content management system
- SEO optimization
- Analytics integration
