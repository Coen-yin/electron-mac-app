# Electron Mac App

A basic Electron application optimized for macOS.

## Features

- Simple, clean macOS native interface
- Proper macOS menu integration
- Ready for packaging as a macOS application

## Development Setup

### Prerequisites

- Node.js (recommended v18+)
- npm or yarn

### Installation

1. Clone this repository:
```
git clone https://github.com/Coen-yin/electron-mac-app.git
cd electron-mac-app
```

2. Install dependencies:
```
npm install
```

### Running the App in Development

To run the app in development mode:

```
npm start
```

## Building for macOS

To build the application for macOS:

```
npm run build
```

This will create a `.dmg` installer and a `.app` package in the `dist` folder.

### Package Only

To package the app without creating installers:

```
npm run pack
```

## Application Structure

- `package.json` - Points to the app's main file and lists dependencies
- `main.js` - Starts the app and creates a browser window to render HTML
- `preload.js` - Runs before the renderer process loads
- `index.html` - A web page to render
- `styles.css` - Stylesheet for the app
- `renderer.js` - JavaScript that runs in the renderer process

## License

MIT
