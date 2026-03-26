# AfriLocate by Chikanma Okorie - File Structure & Guide

## 📁 Complete Directory Structure

```
afrilocate/
│
├── index.html                      # Main website page (open this in browser!)
├── README.md                       # Project overview and documentation
├── GETTING_STARTED.md             # Quick start guide (READ THIS FIRST!)
├── IMPLEMENTATION_GUIDE.md        # Deployment, integration, customization
├── config.json                    # Website configuration and content
├── package.json                   # Node.js configuration
│
├── src/
│   └── styles/
│       ├── main.css              # All styling and responsive design
│       └── main.js               # JavaScript for interactivity
│
├── public/
│   └── images/                   # Placeholder for images
│
└── [other files as added]
```

## 📄 File Descriptions

### Root Level Files

#### 1. **index.html**
- **What it is**: The main HTML file - the actual website
- **What to do**: This is what you open in your browser
- **How to edit**: 
  - Right-click → "Open with" → Code Editor
  - Search for content you want to change
  - Save and refresh browser
- **Contains**: All content sections, forms, structure

#### 2. **README.md**
- **What it is**: Project documentation
- **What it contains**: Project overview, features, structure, integration points
- **Use case**: Reference for understanding the project

#### 3. **GETTING_STARTED.md**
- **What it is**: Quick start guide ⭐ START HERE
- **What it contains**: How to view the website, test features, customization
- **Use case**: First thing to read after receiving the project

#### 4. **IMPLEMENTATION_GUIDE.md**
- **What it is**: Advanced customization and deployment guide
- **What it contains**: 
  - Deployment options (GitHub Pages, Netlify, Vercel)
  - Integration setup (Email, Payment, Analytics)
  - Security, SEO, Performance optimization
- **Use case**: When ready to publish or integrate services

#### 5. **config.json**
- **What it is**: Configuration file with all editable content
- **What it contains**: 
  - Business information
  - Scholarship categories
  - E-book details
  - Testimonials
  - Contact information
- **Use case**: Centralized place to update content
- **Future**: Can be used for dynamic content when migrating to Next.js

#### 6. **package.json**
- **What it is**: Node.js project configuration
- **What it contains**: Project metadata, scripts, dependencies
- **Use case**: For running local server or upgrading to Next.js
- **Commands**:
  ```bash
  npm start          # Start local server
  npm run dev        # Start in dev mode (no cache)
  npm install        # Install dependencies
  ```

---

## 🎨 Styling Files (src/styles/)

### main.css
- **Size**: ~600 lines
- **What it is**: All CSS styling for the entire website
- **Organized into sections**:
  1. **Color Variables** - Brand colors (edit here to change theme)
  2. **General Styles** - Basic HTML element styling
  3. **Navigation Bar** - Sticky nav styling
  4. **Hero Section** - Large banner at top
  5. **Buttons** - All button styles
  6. **Scholarships Section** - Cards and matching form
  7. **E-Book Section** - Book cover and purchase area
  8. **Testimonials Section** - Success stories
  9. **Contact Section** - Contact form
  10. **Footer** - Bottom section
  11. **Responsive Design** - Mobile adaptations

**How to customize colors**:
```css
:root {
    --primary-orange: #FF8C42;      /* Change this to your orange */
    --primary-blue: #1E5A96;        /* Change this to your blue */
    --white: #FFFFFF;
    /* ... rest of colors ... */
}
```

### main.js
- **Size**: ~300 lines
- **What it is**: All JavaScript for interactivity
- **Functions**:
  - Mobile menu toggle
  - Form submissions and validation
  - Success notifications
  - Smooth scrolling
  - Scroll animations
  - Email validation
  - Analytics ready

**No changes needed** unless you want to:
- Change notification messages
- Modify form validation
- Add analytics tracking

---

## 🖼️ Images Folder (public/images/)

- **Current state**: Empty placeholder
- **For each image you add**:
  1. Add image files to this folder
  2. Update `index.html` with image paths
  3. Example:
  ```html
  <img src="public/images/student-photo.jpg" alt="Student name">
  ```

**Images you might want to add**:
- Student photos for testimonials
- University logos
- Country flags
- Hero section background image
- E-book cover image
- Favicon (16x16 icon)

---

## 📝 HTML File Sections

### Inside index.html, sections are organized as:

1. **Navigation Bar** (`<nav class="navbar">`)
   - Logo and branding
   - Navigation links
   - Mobile menu toggle

2. **Hero Section** (`<section class="hero">`)
   - Main headline
   - Subtitle
   - Call-to-action buttons

3. **Scholarships Section** (`<section class="scholarships">`)
   - 4 scholarship type cards
   - Scholarship matching form

4. **E-Book Section** (`<section class="ebook">`)
   - Book cover visualization
   - Feature list
   - Pricing display
   - Purchase buttons

5. **Testimonials Section** (`<section class="testimonials">`)
   - 6 student success stories
   - Ratings and reviews

6. **Contact Section** (`<section class="contact">`)
   - Contact form
   - Contact information

7. **Footer** (`<footer>`)
   - Links
   - Social media
   - Legal links

---

## 🔧 Editing Quick Guide

### Edit Content: Use index.html
```html
<!-- Find the section you want to edit -->
<!-- Change text between opening and closing tags -->
<!-- Save and refresh browser (Ctrl+R or Cmd+R) -->
```

### Edit Styling: Use src/styles/main.css
```css
/* Find the section (marked with comments) */
/* Change colors, fonts, spacing */
/* Save and refresh to see changes */
```

### Edit Behavior: Use src/styles/main.js
```javascript
// Find the function you want to change
// Edit the code
// Save and refresh to test
```

### Edit Settings: Use config.json
```json
{
  "site": {
    "email": "your-email@example.com",
    // Update values
  }
}
```

---

## 🔐 Important Notes

### What NOT to edit without understanding:
- CSS selectors and structure (can break styling)
- JavaScript function dependencies
- HTML element classes and IDs (linked to CSS and JS)

### Safe to edit:
- Text content (titles, descriptions, testimonials)
- Email addresses and phone numbers
- Prices and offers
- Colors (in :root section of CSS)
- Button text
- Form labels

### Before publishing:
- Test website in browser
- Check all forms work
- Test on mobile phone
- Update all placeholder text
- Replace with real information

---

## 🚀 Publishing Steps

1. **Customize**: Edit index.html and config.json
2. **Test**: Open in browser, try all features
3. **Integrate**: Set up email (Mailchimp), payment (Stripe), analytics (Google)
4. **Deploy**: Choose hosting (Netlify, Vercel, or traditional host)
5. **Monitor**: Track analytics and form submissions
6. **Update**: Keep content fresh and current

---

## 📚 File Dependencies

```
index.html depends on:
  ├─ src/styles/main.css (styling)
  └─ src/styles/main.js (interactivity)

src/styles/main.js uses:
  ├─ DOM queries (built into browser)
  └─ JavaScript Fetch API (for forms - optional)

config.json is:
  └─ Reference file (not currently used by code,
     but ready for dynamic implementation)
```

---

## 🎯 Common Tasks

### Change Site Name
Files to edit: `index.html` (find and replace "AfriLocate")

### Change Brand Colors
Files to edit: `src/styles/main.css` (edit :root variables)

### Update Contact Info
Files to edit: `index.html` (contact section), `config.json`

### Add Student Photos
Files to edit: `index.html` (find testimonial cards), add img tags
Files to add: Images to `public/images/`

### Update Testimonials
Files to edit: `index.html` (find testimonial cards), `config.json`

### Change E-Book Price
Files to edit: `index.html` (find price in e-book section), `config.json`

### Update Scholarship Info
Files to edit: `index.html` (find scholarship cards), `config.json`

---

## 📞 Support Quick Links

- **Editing HTML**: [W3Schools HTML](https://www.w3schools.com/html/)
- **CSS Help**: [W3Schools CSS](https://www.w3schools.com/css/)
- **JavaScript Help**: [JavaScript Info](https://javascript.info/)
- **VS Code**: [VS Code Docs](https://code.visualstudio.com/docs/)

---

## ✅ Checklist

- [ ] Read `GETTING_STARTED.md` first
- [ ] Open `index.html` in browser to see the website
- [ ] Test all buttons and forms
- [ ] Review `config.json` for editable content
- [ ] Edit content as needed in `index.html`
- [ ] Customize colors in `main.css` if desired
- [ ] Test changes in browser
- [ ] Read `IMPLEMENTATION_GUIDE.md` when ready to deploy
- [ ] Follow deployment instructions
- [ ] Set up integrations (email, payment, analytics)
- [ ] Monitor and maintain website

---

**Version**: 1.0  
**Last Updated**: March 2024  
**Project**: AfriLocate by Chikanma Okorie - Study Abroad Scholarship Platform
