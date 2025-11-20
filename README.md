# Minimal React Boilerplate

A bare-minimum React application setup with modern tooling and zero bloat.

## Features

- ⚡ React 19.2.0
- 📦 Webpack 5 for bundling
- 🎨 CSS support
- 🔥 Hot reload for development
- 🏗️ Production build optimization
- 🚀 Zero configuration required

## Getting Started

### Prerequisites

- Node.js 20 or higher
- npm

### Installation

1. Clone this repository:
```bash
git clone <your-repo-url>
cd react-boilerplate
```

2. Install dependencies:
```bash
npm install
```

### Development

Start the development server:
```bash
npm start
```

The app will be available at `http://localhost:3000`

### Production Build

Create a production build:
```bash
npm run build
```

The built files will be in the `build` directory.

## Deployment Options

Since this is a static React app, you can deploy it to various platforms:

### Quick Deploy Examples

**Azure Static Web Apps (CLI):**
```bash
npm install -g @azure/static-web-apps-cli
npm run build
swa deploy ./build
```

**GitHub Pages:**
```bash
npm install --save-dev gh-pages
# Add to package.json scripts: "deploy": "gh-pages -d build"
npm run build
npm run deploy
```

## Project Structure

```
src/
├── components/
│   └── App.js          # Main App component
├── styles/
│   └── index.css       # Global styles
├── index.html          # HTML template
└── index.js            # Application entry point
```

## What's Included

- **React**: The core React library
- **React DOM**: React rendering for the web
- **Webpack**: Module bundler with dev server
- **Babel**: JavaScript transpiler for JSX
- **CSS Loader**: For importing CSS files
- **HTML Webpack Plugin**: Generates HTML file

## What's NOT Included

This is a minimal boilerplate, so it deliberately excludes:
- Routing (React Router)
- State management (Redux, Context API complexity)
- UI frameworks (Bootstrap, Material-UI, etc.)
- Linting (ESLint)
- Formatting (Prettier)
- TypeScript
- Testing frameworks
- CSS preprocessors

Add these as needed for your specific project requirements.

## License

MIT
