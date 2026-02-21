# .NET Developer Portfolio Website

A modern, professional portfolio website for a freelance .NET developer with 3+ years of experience. Built with clean HTML5, CSS3, and JavaScript, featuring dark/light mode, responsive design, and SEO optimization.

## Features

### 🎨 Modern Design
- Clean, minimalistic design with developer-focused aesthetic
- Dark/light mode toggle with system preference detection
- Responsive design optimized for all devices
- Smooth animations and transitions
- Professional color scheme and typography

### 📱 Responsive Layout
- Mobile-first approach
- Optimized for desktop, tablet, and mobile devices
- Touch-friendly navigation and interactions
- Adaptive grid layouts

### 🚀 Performance Optimized
- Fast loading times
- Optimized images and assets
- Clean, semantic HTML structure
- Efficient CSS and JavaScript
- Lazy loading for better performance

### 🔍 SEO Optimized
- Comprehensive meta tags
- Structured data (Schema.org)
- Semantic HTML markup
- Alt tags for accessibility
- Open Graph and Twitter Card support

## Pages Structure

### 🏠 Home Page (`index.html`)
- Hero section with professional introduction
- Overview of experience and expertise
- Featured technologies showcase
- Project previews
- Service highlights
- Call-to-action sections

### 👤 About Page (`about.html`)
- Professional journey and background
- Comprehensive technical skills grid
- Domain expertise (Healthcare, HR, Finance)
- Professional timeline
- Why choose me section

### 💼 Projects Page (`projects.html`)
- Detailed showcase of 6 major projects:
  - **Onmed**: Healthcare appointment platform
  - **OnMed Station**: Healthcare kiosk integration
  - **Diagnostic Application**: WPF desktop app
  - **Quikit**: Business automation platform
  - **Enhance Patient Finance**: Legacy system modernization
  - **Emossy HRMS**: HR management system
- Technology stack for each project
- Project features and achievements

### 🛠️ Services Page (`services.html`)
- Web Application Development
- Desktop Application Development
- API Development & Integration
- Legacy System Migration (.NET 4.x → .NET 8.0)
- Cloud Integration (Azure/AWS)
- Microsoft Teams & Power Automate Integration
- Development process explanation
- Pricing models and engagement options

### 📧 Contact Page (`contact.html`)
- Professional contact form with validation
- Contact information and response times
- Social media links
- FAQ section
- Scheduling options
- Project inquiry form with budget and timeline options

## Technologies Used

### Frontend
- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with CSS custom properties
- **JavaScript**: Interactive features and functionality
- **Google Fonts**: Inter font family for clean typography

### Key Features Implemented
- CSS Grid and Flexbox for layouts
- CSS Custom Properties for theming
- Intersection Observer API for scroll animations
- LocalStorage for theme persistence
- Form validation and handling
- Mobile-responsive navigation
- Accessible design patterns

## File Structure

```
dotnet-portfolio/
├── index.html              # Home page
├── about.html              # About page
├── projects.html           # Projects showcase
├── services.html           # Services offered
├── contact.html            # Contact form and info
├── css/
│   └── styles.css          # Main stylesheet
├── js/
│   └── script.js           # Interactive functionality
├── assets/                 # Images and other assets
└── README.md              # This file
```

## Setup and Deployment

### Local Development
1. Clone or download the project files
2. Open `index.html` in a web browser
3. For development, use a local server (e.g., Live Server in VS Code)

### Customization

#### Personal Information
Replace placeholder content throughout all HTML files:
- `[Your Name]` → Your actual name
- Email addresses → Your contact email
- Social media links → Your LinkedIn, GitHub profiles
- Project descriptions → Your actual projects
- Professional timeline → Your career history

#### Branding
1. **Colors**: Modify CSS custom properties in `styles.css`:
   ```css
   :root {
     --accent-primary: #your-color;
     --accent-secondary: #your-secondary-color;
   }
   ```

2. **Typography**: Change font in `styles.css`:
   ```css
   body {
     font-family: 'YourFont', sans-serif;
   }
   ```

3. **Logo**: Add your logo to the `.logo` class or replace with an image

#### Content Updates
- Update project descriptions in `projects.html`
- Modify services in `services.html`
- Customize the about section in `about.html`
- Update contact information in `contact.html`

### Hosting Options

#### 1. Netlify (Recommended)
1. Create a Netlify account
2. Drag and drop the project folder to Netlify dashboard
3. Your site will be live with a custom URL
4. Optional: Configure custom domain

#### 2. Vercel
1. Create a Vercel account
2. Import project from GitHub or upload files
3. Deploy with zero configuration
4. Get HTTPS URL automatically

#### 3. Azure Static Web Apps
1. Create Azure account
2. Use Azure Static Web Apps service
3. Deploy directly from GitHub
4. Benefit from global CDN

#### 4. GitHub Pages
1. Create a GitHub repository
2. Upload all files
3. Enable GitHub Pages in repository settings
4. Access via `username.github.io/repository-name`

### Form Configuration

The contact form currently shows success messages client-side. For production:

1. **Netlify Forms**: Add `netlify` attribute to form tag
2. **Formspree**: Add Formspree action URL to form
3. **Custom Backend**: Implement server-side form processing
4. **Email Integration**: Set up email notifications for form submissions

### SEO Enhancements

#### Before Going Live:
1. Update all meta descriptions with specific content
2. Add Google Analytics tracking code
3. Submit sitemap to Google Search Console
4. Optimize images with proper alt tags
5. Test page speed with Google PageSpeed Insights

#### Ongoing SEO:
- Regularly update project portfolio
- Add blog section for technical articles
- Build backlinks from professional networks
- Monitor search rankings and adjust content

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Features

- **Lazy Loading**: Images and non-critical content
- **Code Splitting**: Modular JavaScript
- **Optimized Assets**: Compressed images and minified code
- **Caching**: Browser caching for static assets
- **CDN Ready**: Optimized for content delivery networks

## Accessibility Features

- **ARIA Labels**: Screen reader support
- **Keyboard Navigation**: Full keyboard accessibility
- **Color Contrast**: WCAG compliant color ratios
- **Semantic HTML**: Proper heading structure and landmarks
- **Focus Indicators**: Clear focus states for interactive elements

## Security Considerations

- **Form Validation**: Client and server-side validation
- **XSS Protection**: Sanitized user inputs
- **HTTPS Ready**: Secure connection support
- **Privacy**: No unnecessary tracking or data collection

## Future Enhancements

### Potential Additions:
- **Blog Section**: Technical articles and tutorials
- **Testimonials**: Client feedback and reviews
- **Case Studies**: Detailed project breakdowns
- **Resume Download**: PDF resume generation
- **Multi-language Support**: Internationalization
- **Advanced Animations**: Framer Motion or similar
- **CMS Integration**: Content management system

### Technical Improvements:
- **TypeScript**: Type safety for JavaScript
- **Sass/SCSS**: Enhanced CSS preprocessing
- **Build System**: Webpack or Vite for optimization
- **Testing**: Unit and integration tests
- **PWA Features**: Service worker and offline support

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

For questions or issues with this portfolio template:
1. Check the documentation above
2. Review the code comments
3. Test in different browsers
4. Validate HTML and CSS

## Credits

- **Design Inspiration**: Modern portfolio best practices
- **Icons**: SVG icons for social media and features
- **Typography**: Google Fonts (Inter)
- **Color Scheme**: Professional developer aesthetic

---

**Ready to launch your professional .NET developer portfolio? Customize the content, deploy to your preferred platform, and start attracting new clients!**
