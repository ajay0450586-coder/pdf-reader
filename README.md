# PDF Reader

A modern PDF reader web application built with React and JavaScript using Vite as the build tool.

## Features

- **PDF Upload**: Drag and drop or click to browse and select PDF files
- **PDF Rendering**: Fast and reliable PDF rendering using PDF.js library
- **Page Navigation**: Navigate between pages using Previous/Next buttons or keyboard arrow keys
- **Zoom Controls**: Zoom in/out with buttons or reset to 100%
- **Responsive Design**: Works on desktop and mobile devices
- **Modern UI**: Beautiful gradient background with clean interface

## Tech Stack

- **React**: UI library for building the interface
- **Vite**: Fast build tool and development server
- **PDF.js**: Powerful PDF rendering library

## Getting Started

### Prerequisites

- Node.js 18+ installed

### Installation

```bash
# Navigate to the project directory
cd pdf-reader

# Install dependencies
npm install
```

### Development

```bash
# Start development server
npm run dev
```

The app will be available at http://localhost:5173/

### Production Build

```bash
# Build for production
npm run build
```

The production files will be in the `dist/` folder.

### Preview Production Build

```bash
# Preview the production build
npm run preview
```

## Usage

1. **Upload PDF**: Click on the drop zone or drag and drop a PDF file
2. **View PDF**: The PDF will be rendered on the canvas
3. **Navigate**: Use Previous/Next buttons or arrow keys to change pages
4. **Zoom**: Use + / - buttons or click on the percentage to reset
5. **Close**: Click "Close PDF" to remove the current PDF

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| ← | Previous page |
| → | Next page |
| ↑ | Previous page |
| ↓ | Next page |

## Project Structure

```
pdf-reader/
├── public/
│   └── favicon.svg
├── src/
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## License

MIT
