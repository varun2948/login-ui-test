# HOTOSM UI Login Component Demo

A demonstration of the HOTOSM UI login component showcasing authentication flows for OpenStreetMap (OSM) and Google integration.

## Features

- 🔐 **OSM Authentication**: Seamless integration with OpenStreetMap accounts using OAuth 2.0
- 🔑 **Google Authentication**: Google OAuth integration for users with Google accounts
- 🎨 **HOT Theming**: Consistent branding and styling across all authentication flows
- 📱 **Responsive Design**: Mobile-first approach with adaptive layouts
- 🌐 **WebAwesome Integration**: Built with modern web components

## Live Demo

Visit the [live demo](https://[your-username].github.io/login-ui-test/) to see the authentication modal in action.

## Usage

The login component is implemented as part of the header component and can be used independently:

```html
<hot-header 
    title="Your App" 
    size="medium" 
    showLogin="true"
    drawer="true">
</hot-header>
```

## Configuration

```javascript
// Header component properties
{
    title: "App Name",           // Application title
    size: "small|medium|large",  // Header size variant
    showLogin: true,             // Enable login functionality
    drawer: true,                // Show navigation drawer
    borderBottom: true,          // Show bottom border
    logo: "logo-url",            // Custom logo URL
    tabs: [],                    // Navigation tabs
    drawerLinks: []              // Drawer navigation links
}
```

## Development

This demo is built using:
- HTML5
- CSS3 with custom HOTOSM theming
- JavaScript ES6 modules
- HOTOSM UI components

## License

This project is part of the HOTOSM UI library.
