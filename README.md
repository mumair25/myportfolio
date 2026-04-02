# Advanced Personal Portfolio Website

A modern, premium personal portfolio website built with Bootstrap 5, custom CSS, and JavaScript.

## Features

- **Dark Mode by Default** with smooth theme switching
- **Responsive Design** using Bootstrap grid and custom breakpoints
- **Smooth Animations** with AOS (Animate On Scroll) library
- **Custom Cursor** with interactive effects
- **Typing Animation** in hero section
- **Progress Bars** for skills with animation
- **Project Filtering** with smooth transitions
- **Contact Form** with validation
- **Sticky Navigation** with active link highlighting
- **Back to Top** button with animation
- **Preloader** animation on page load

## File Structure

```
umair-pf/
├── index.html          # Main HTML file
├── css/
│   └── style.css       # Custom styles
├── js/
│   └── script.js       # JavaScript functionality
└── assets/
    └── images/         # Image assets
```

## Required Images

Place the following images in the `assets/images/` folder:

1. `profile.jpg` - Your profile picture (400x400px recommended)
2. `about.jpg` - About section image (600x400px recommended)
3. `project1.jpg` - First project screenshot (800x600px recommended)
4. `project2.jpg` - Second project screenshot (800x600px recommended)
5. `project3.jpg` - Third project screenshot (800x600px recommended)
6. `client1.jpg` - First client testimonial photo (100x100px recommended)
7. `client2.jpg` - Second client testimonial photo (100x100px recommended)

## Customization

### Colors

Edit the CSS variables in `css/style.css` to change the color scheme:

```css
:root {
  --primary-color: #6366f1; /* Main brand color */
  --secondary-color: #8b5cf6; /* Secondary color */
  --accent-color: #f59e0b; /* Accent color */
  --dark-bg: #0f0f23; /* Dark background */
  --darker-bg: #0a0a14; /* Darker background */
  --text-light: #ffffff; /* Light text */
  --text-dark: #1f2937; /* Dark text */
}
```

### Content

Update the content in `index.html`:

- **Hero Section**: Change name, title, and description
- **About Section**: Update personal information and timeline
- **Skills Section**: Modify skills and percentages
- **Projects Section**: Add your actual projects
- **Services Section**: Customize services offered
- **Contact Section**: Update contact information

### JavaScript

Modify `js/script.js` for:

- **Typing Animation**: Change the words array
- **Theme**: Adjust theme colors
- **Animations**: Customize animation timings

## Dependencies

The website uses the following external libraries (CDN):

- **Bootstrap 5.3.0**: CSS framework
- **AOS 2.3.1**: Animate On Scroll library
- **Font Awesome 6.4.0**: Icons

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance

- Optimized CSS with CSS variables
- Efficient JavaScript with event delegation
- Lazy loading for images
- Minified external dependencies

## Deployment

1. Upload all files to your web server
2. Ensure the folder structure is maintained
3. Add the required images to `assets/images/`
4. Test all functionality

## License

This project is open source and available under the MIT License.

## Credits

- Bootstrap: https://getbootstrap.com/
- AOS: https://michalsnik.github.io/aos/
- Font Awesome: https://fontawesome.com/
