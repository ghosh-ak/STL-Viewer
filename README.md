# STL Viewer

A lightweight, browser-based 3D viewer for STL (stereolithography) files with bilingual support.

## Features

- **STL File Upload**: Load and visualize binary or ASCII STL files
- **Interactive 3D Navigation**:
  - Left-click + drag to rotate the model
  - Right-click + drag to pan the view
  - Scroll to zoom in/out
- **Display Options**:
  - Toggle edge visibility
  - Toggle transparency mode
  - 6 orthogonal view buttons (Front, Back, Left, Right, Top, Bottom)
  - Reset view button to return to initial state
- **Bilingual Support**: Switch between Japanese (日本語) and English
- **File Inspector**: View detailed file data and statistics
- **Modern UI**: Clean, responsive interface with real-time status updates

## Usage

1. Open `index.html` in a modern web browser
2. Click the "📁 STLアップロード" (Upload STL) button to select an STL file
3. Use mouse controls to navigate the 3D model:
   - **Rotate**: Left-click and drag
   - **Pan**: Right-click and drag
   - **Zoom**: Scroll wheel
4. Use view buttons to quickly switch to orthogonal perspectives:
   - **Front/Back**: X-Z plane views
   - **Left/Right**: Y-Z plane views
   - **Top/Bottom**: X-Y plane views
5. Use the checkboxes to toggle edge display and transparency
6. Click "ビューリセット" (Reset View) to restore the initial view
7. Select your preferred language from the dropdown

## Technical Details

- Built with **Three.js** for 3D rendering
- Supports both binary and ASCII STL file formats
- Uses OrbitControls for intuitive 3D navigation
- No build process required - runs directly in the browser
- **Coordinate System**: Models are displayed using the standard CAD coordinate system (X: horizontal, Y: depth, Z: vertical) for consistency with design software like OpenSCAD and IdeaMaker

## Browser Requirements

Modern browser with WebGL support (Chrome, Firefox, Edge, Safari)

## Credits

Powered by [Three.js](https://threejs.org/)
