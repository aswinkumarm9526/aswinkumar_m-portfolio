# 3D Portfolio - Enhanced Features Guide

## 🎨 New Features Added

### 1. **Gender Theme Variants** (Male / Female)
- Located in the top navigation bar (♂/♀ buttons)
- **Male Theme**: Orange/gold accent color (#f5a623 dark, #e09010 light)
- **Female Theme**: Pink/magenta accent color (#ff6b9d dark, #d94b97 light)
- Affects all accent colors, buttons, and lighting in 3D viewer
- Saved to localStorage for persistence

### 2. **Dark/Light Theme Toggle** (☀️/🌙)
- Full theme system with proper color contrast
- Persists across page reloads
- Affects:
  - Background colors
  - Text colors
  - Border colors
  - Weather effect colors
  - 3D viewer background

### 3. **Weather Effects** (●/🌧️/❄️)
- **Normal Mode**: Clear sky, no effects
- **Rain Mode**: Realistic falling raindrops with physics
  - Diagonal motion with gravity
  - Variable opacity and speeds
  - Adaptive to light/dark theme
- **Snow Mode**: Gentle falling snowflakes with wobble
  - Slower descent speed
  - Wobbling horizontal movement
  - Beautiful light-responsive colors

#### Technical Details:
- Canvas-based rendering for smooth 60fps
- Auto-resizing with window
- Particle-based physics system
- Theme-aware coloring

### 4. **Interactive 3D Viewer**
Located in the **3D Models** page section

#### Features:
- **WebGL Rendering**: Three.js powered viewport
- **Model Interaction**:
  - Left-click + drag: Orbit camera around model
  - Scroll wheel: Zoom in/out
  - Middle-click + drag: Pan camera
- **Auto-rotation**: Automatically rotating when idle (disable with button)
- **Advanced Lighting**:
  - Ambient light for base illumination
  - Directional light for shadows
  - Gender-colored accent light (responds to theme toggle)
  - Back rim light for depth

#### Viewer Controls:
- **Reset View**: Resets camera to default position
- **Toggle Ortho**: Switch between perspective and orthographic projection
- **Auto Rotate**: Toggle automatic model rotation
- **Screenshot**: Download rendered viewport as PNG

#### Live Statistics:
- FPS counter (frames per second)
- Polygon count (triangle count)
- Material count
- Live light count

#### Demo Models:
The viewer comes pre-loaded with 3 demo models from Three.js CDN:
1. **Damaged Helmet** - Metallic sci-fi helmet with PBR materials
2. **Flamingo** - Character model with complex geometry
3. **Horse** - Organic character model

#### How to Add Your Own Models:
The 3D viewer supports GLB/GLTF format models. To load your own:
1. Convert your model to GLB or GLTF format (use Blender, Maya, Cinema4D, etc.)
2. Upload to a web-accessible location (e.g., CDN, GitHub Pages, etc.)
3. Modify the `demoModels` array in the JavaScript section (around line 3645):
```javascript
demoModels: [
  {
    name: 'Your Model Name',
    url: 'https://your-cdn.com/model.glb'
  }
]
```

### 5. **Color Scheme Integration**

#### Dark Theme (Default)
- Background: Deep blue-gray (#07090f)
- Surface: Dark blue (#111520)
- Text: Light gray (#e8eaf0)
- Accent: Orange/Gold or Pink (gender-dependent)

#### Light Theme
- Background: Off-white (#f2f2ef)
- Surface: Pure white (#ffffff)
- Text: Dark gray (#111218)
- Accent: Darker orange/gold or pink (gender-dependent)

### 6. **Responsive Design**
All new features are fully responsive:
- Mobile-friendly weather canvas
- 3D viewer adapts to all screen sizes
- Touch-friendly controls (in 3D viewer)
- Responsive grid layouts

## 🛠️ Technical Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **3D Graphics**: Three.js r128 (CDN)
- **3D Controls**: OrbitControls (Three.js)
- **3D Loading**: GLTFLoader (Three.js)
- **Weather Effects**: Canvas 2D API
- **Storage**: LocalStorage for theme/gender/weather preferences

## 🎯 How to Use

### Switching Themes
1. Click the ♂ or ♀ button to change gender theme (color accent)
2. Click the ☀️/🌙 button to toggle dark/light mode
3. Click the ●/🌧️/❄️ buttons to change weather effect

### Using the 3D Viewer
1. Navigate to the **3D Models** page
2. Interact with the model using mouse controls:
   - Rotate: Left-click + drag
   - Zoom: Scroll wheel
   - Pan: Middle-click + drag
3. Use the control buttons to:
   - Reset camera position
   - Switch to orthographic view
   - Toggle auto-rotation
   - Take a screenshot

### Customizing the Viewer
- Change color scheme: Modify CSS custom properties in `<style>` section
- Change 3D models: Update the `window.viewer3D.demoModels` array
- Adjust lighting: Modify the `setupLighting()` function
- Change grid: Modify `THREE.GridHelper` parameters

## 🎬 Weather Effects Details

### Rain Effect
- 100 raindrops simulate natural rainfall
- Physics-based movement with wind simulation
- Opacity variation for depth perception
- Theme-aware color matching

### Snow Effect
- 80 snowflakes with gentle falling motion
- Wobble animation simulates wind resistance
- Larger particles than rain for visibility
- Beautiful glow in light theme

### Performance
- Both effects run at 60fps on most devices
- Uses requestAnimationFrame for smooth animation
- Auto-resizes canvas on window resize
- Negligible performance impact on main page

## 📱 Browser Compatibility
- Chrome/Edge: Full support
- Firefox: Full support
- Safari: Full support (WebGL required for 3D)
- Mobile browsers: Supported with touch controls

## 🔧 Troubleshooting

### 3D Viewer Not Showing
- Check console (F12) for errors
- Ensure Three.js CDN is accessible
- Verify canvas element with id="canvas-3d" exists

### Weather Effects Not Working
- Check if weatherCanvas element exists
- Verify canvas context is available (2D)
- Check browser console for errors

### Theme Not Saving
- Check if localStorage is enabled
- Clear browser cache and reload
- Check browser developer tools > Application > Storage

## 📝 File Locations
- Main portfolio: `ASWIN_KUMAR_M_Portfolio.html`
- 3D viewer referenced models: CDN-hosted (no local files needed)
- Video assets: `assets/` folder

---

**Created**: February 2026  
**Features**: Male/Female themes, Dark/Light modes, Weather effects, 3D WebGL viewer
