# pillow-boilerplate

A modernized AngularJS boilerplate that integrates Webpack, npm scripts, and ES6+ syntax to provide a contemporary development experience for AngularJS applications.

## Features

- **Modern JavaScript**: Written using ES6+ and compiled via Babel.
- **Module Bundling**: Powered by Webpack for efficient asset management.
- **Routing**: Integrated with `@uirouter/angularjs` for robust state-based routing.
- **Scoped CSS**: Support for CSS Modules (using `:local`) to prevent style leakage between components.
- **Linting**: Pre-configured ESLint with the StandardJS style guide.
- **Developer Experience**: Includes a dev server with Hot Module Replacement (HMR) and an automated build process.

## Getting Started

### Prerequisites

- **Node.js**: v4.0.0 or higher
- **npm**: v3.0.0 or higher

### Installation

Clone the repository and install the dependencies:

```bash
git clone https://github.com/1MoreBuild/pillow-boilerplate.git
cd pillow-boilerplate
npm install
```

## Usage

### Development

To start the development server with hot reloading:

```bash
npm run dev
# or
npm start
```
The application will be available at `http://localhost:3000`.

### Production Build

To create an optimized production bundle in the `dist/` directory:

```bash
npm run build
```

To generate a bundle analyzer report to visualize your bundle size:

```bash
npm run build --report
```

### Linting

To run the linter and check for code quality issues:

```bash
npm run lint
```

## Project Structure

- `src/`: Application source code.
  - `main/`: Main application module containing components, services, and views.
  - `app.js`: Application entry point.
  - `app.routes.js`: Global route configuration.
- `config/`: Webpack and environment configurations.
- `index.template.html`: The HTML template used for the build process.
