# Minimal React + TypeScript Boilerplate

A bare-minimum React application setup with TypeScript, modern tooling and zero bloat.

## Features

- React 19 with automatic JSX runtime
- TypeScript 5.9+ with strict mode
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

Opens `http://localhost:3000` with hot reloading — changes are reflected instantly. Webpack-dev-server handles HMR natively, no nodemon needed.

### Type Check

```bash
npm run typecheck
```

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
│   └── App.tsx         # Main App component
├── img/                # Static images (import in TSX)
├── styles/
│   └── index.css       # Global styles
├── types/
│   └── global.d.ts     # Module declarations (CSS, images)
├── index.html          # HTML template
└── index.tsx           # Entry point
```

## What's Included

| Package | Purpose |
|---------|---------|
| React + ReactDOM | UI library |
| TypeScript | Static type checking |
| Webpack 5 | Bundling + dev server + HMR |
| ts-loader | TypeScript compilation |
| CSS/Style Loader | CSS imports |
| MiniCssExtractPlugin | CSS extraction in production |

## What's NOT Included

Routing, state management, linting, testing, CSS preprocessors — add only what you need.

## License

MIT
