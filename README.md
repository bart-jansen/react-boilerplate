# Minimal React Boilerplate

A bare-minimum React application setup with modern tooling and zero bloat.

## Features

- React 19 with automatic JSX runtime
- Webpack 5 with dev server & hot module replacement
- CSS support (extracted to separate file in production)
- Image/asset imports (`src/img/`)
- Source maps for easy debugging
- Content-hashed filenames in production builds

## Getting Started

### Prerequisites

- Node.js 20 or higher

### Installation

```bash
git clone <your-repo-url>
cd react-boilerplate
npm install
```

### Development

```bash
npm start
```

Opens `http://localhost:3000` with hot reloading — changes are reflected instantly without a full page refresh. No nodemon needed; webpack-dev-server handles HMR natively.

### Production Build

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
src/
├── components/
│   └── App.js          # Main App component
├── img/                # Static images (import in JS)
├── styles/
│   └── index.css       # Global styles
├── index.html          # HTML template
└── index.js            # Entry point
```

## What's Included

| Package | Purpose |
|---------|---------|
| React + ReactDOM | UI library |
| Webpack 5 | Bundling + dev server + HMR |
| Babel | JSX + modern JS transpilation |
| CSS/Style Loader | CSS imports |
| MiniCssExtractPlugin | CSS extraction in production |

## What's NOT Included

Routing, state management, TypeScript, linting, testing — add only what you need.

## License

MIT
