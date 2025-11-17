# CLAUDE.md - AI Assistant Guide for Think-space

**Last Updated:** 2025-11-17
**Project:** Think-space - AI-Powered Image Search & 3D Visualization
**Tech Stack:** React 19 + Three.js + Vite + TypeScript + Gemini AI

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Key Conventions & Patterns](#key-conventions--patterns)
4. [Development Workflows](#development-workflows)
5. [Component Architecture](#component-architecture)
6. [State Management](#state-management)
7. [Working with the 3D Scene](#working-with-the-3d-scene)
8. [AI Integration](#ai-integration)
9. [Common Tasks & Recipes](#common-tasks--recipes)
10. [Testing Guidelines](#testing-guidelines)
11. [Important Gotchas](#important-gotchas)
12. [File Reference](#file-reference)

---

## Project Overview

### What This Application Does

Think-space is an interactive web application that enables natural language image search with immersive 3D visualization. Users can:

- Type queries like "winter scenes" or "circular shapes"
- View matching images in 3D space (sphere or grid layout)
- Interact with a 3D environment using intuitive camera controls
- Browse all images through a sidebar panel
- Toggle X-ray mode to see image descriptions

### Core Technologies

| Technology | Purpose | Version |
|------------|---------|---------|
| React | UI framework | 19.1.0 |
| Three.js | 3D rendering | 0.176.0 |
| React Three Fiber | React renderer for Three.js | 9.1.2 |
| Zustand | State management | 5.0.4 |
| Vite | Build tool & dev server | 6.2.0 |
| TypeScript | Type safety | 5.8.2 |
| Google Gemini | AI search | 0.12.0 |

### Application Flow

```
User Input → Gemini AI → Image Filtering → 3D Visualization → User Interaction
     ↓            ↓              ↓                ↓                  ↓
  Search UI   API Call    Highlight Logic   Three.js Scene     Camera Controls
```

---

## Codebase Structure

### Directory Layout

```
Think-space/
├── Components/
│   ├── App.jsx              # Main application container
│   ├── PhotoViz.jsx         # 3D scene & camera logic
│   ├── PhotoNode.jsx        # Individual image billboards
│   ├── Sidebar.jsx          # Image list panel
│   └── index.tsx            # React DOM entry point
│
├── State/
│   ├── store.js             # Zustand store definition
│   ├── actions.js           # State mutations & business logic
│   ├── llm.js               # Gemini API integration
│   └── prompts.js           # LLM prompt templates
│
├── Config/
│   ├── package.json         # Dependencies & scripts
│   ├── tsconfig.json        # TypeScript config
│   ├── vite.config.ts       # Vite build config
│   └── .env.local           # Environment variables (not in repo)
│
├── Public/
│   ├── meta.json            # 434+ image descriptions
│   ├── sphere.json          # 3D sphere coordinates
│   └── umap-grid.json       # 2D grid coordinates
│
├── Styles/
│   └── index.css            # Global styles (dark theme)
│
└── Docs/
    ├── README.md            # Setup instructions
    ├── UPDATES.md           # Detailed project status
    └── CLAUDE.md            # This file
```

### File Organization Principles

- **Flat structure:** All components in root (suitable for small app)
- **Separation of concerns:** UI, state, and logic are separate
- **Data-driven:** Layouts and metadata in JSON files
- **Configuration centralized:** All configs in root level

---

## Key Conventions & Patterns

### Code Style

#### JavaScript/React
- **Functional components** with hooks (no class components)
- **ES6+ syntax** (arrow functions, destructuring, spread operators)
- **JSX** for component markup
- **Conditional rendering** with ternary operators

```javascript
// Good - current pattern
const Component = ({ prop }) => {
  const value = useStore(state => state.value)
  return <div>{value ? <Child /> : null}</div>
}
```

#### TypeScript
- **Mixed JS/TS codebase** - config files use TS, components use JSX
- **No strict types enforced** - permissive tsconfig
- **Type inference preferred** over explicit types

```typescript
// Current pattern in vite.config.ts
export default defineConfig({
  server: { port: 3000, host: '0.0.0.0' }
})
```

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Components | PascalCase | `PhotoNode.jsx` |
| Files | PascalCase for components, camelCase for utilities | `App.jsx`, `store.js` |
| Functions | camelCase | `sendQuery()`, `setLayout()` |
| State variables | camelCase | `isFetching`, `highlightNodes` |
| Constants | UPPER_SNAKE_CASE (rare) | N/A in current code |
| CSS classes | kebab-case | `.search-input`, `.layout-button` |

### Import Patterns

```javascript
// React imports
import { useState, useEffect } from 'react'

// Third-party libraries
import { Canvas } from '@react-three/fiber'
import { Billboard } from '@react-three/drei'

// State management
import useStore from './store.js'
import * as actions from './actions.js'

// Relative imports
import PhotoNode from './PhotoNode.jsx'
```

### State Access Pattern

```javascript
// Direct store access (in actions.js)
import useStore from './store.js'
const store = useStore.getState()
store.images // Access state

// Component subscription (in components)
const images = useStore(state => state.images) // Subscribe to specific state
```

---

## Development Workflows

### Initial Setup

```bash
# 1. Install dependencies
npm install

# 2. Create environment file
cat > .env.local << EOF
GEMINI_API_KEY=your_gemini_api_key_here
EOF

# 3. Start development server
npm run dev

# 4. Open browser
# Navigate to http://localhost:3000
```

### Development Server

```bash
npm run dev
# Runs Vite dev server on http://localhost:3000
# Features:
# - Hot Module Replacement (HMR)
# - Fast refresh for React
# - Instant updates on file save
```

### Building for Production

```bash
npm run build
# Output: dist/ directory
# - Minified and optimized
# - Code splitting
# - Asset hashing
```

### Previewing Production Build

```bash
npm run preview
# Serves the dist/ folder locally
# Test production build before deployment
```

### Making Changes

1. **Edit component files** (`.jsx` or `.tsx`)
2. **Save** - HMR updates browser automatically
3. **Test** in browser at localhost:3000
4. **Commit** when feature is complete

---

## Component Architecture

### Component Hierarchy

```
App (App.jsx)
├── PhotoViz (PhotoViz.jsx)
│   └── SceneContent
│       └── PhotoNode (PhotoNode.jsx) × 434
└── Sidebar (Sidebar.jsx)
```

### Component Responsibilities

#### App.jsx (Main Container)
**Purpose:** Top-level layout and UI controls

**Manages:**
- Search input and submission
- Layout toggle buttons (sphere/grid)
- X-ray mode checkbox
- Sidebar toggle
- Caption display (AI commentary)
- Clear search functionality

**Key State:**
```javascript
const [searchQuery, setSearchQuery] = useState('')
const isFetching = useStore(state => state.isFetching)
const caption = useStore(state => state.caption)
const layout = useStore(state => state.layout)
```

**Key Functions:**
```javascript
handleSearch() // Triggers AI search via actions.sendQuery()
handleClear()  // Clears search via actions.clearQuery()
```

#### PhotoViz.jsx (3D Scene)
**Purpose:** Manages Three.js 3D scene and camera

**Contains:**
- `<Canvas>` - Three.js/Fiber root
- `SceneContent` - Inner component with scene logic
- Camera animation logic
- Auto-rotation system
- TrackballControls

**Key Logic:**
```javascript
// Camera animation to selected image
useEffect(() => {
  if (targetImage) {
    camera.position.lerp(targetPosition, 0.05)
  }
}, [targetImage])

// Auto-rotation
useFrame(() => {
  if (!isInteracting) {
    camera.position.applyAxisAngle(upVector, rotationSpeed)
  }
})
```

#### PhotoNode.jsx (Individual Images)
**Purpose:** Renders single image as 3D billboard

**Features:**
- Billboard (always faces camera)
- Image texture loading
- Opacity animation (highlight/dim)
- X-ray mode text overlay
- Click handler for selection

**Props:**
```javascript
{
  id: string,           // e.g., "photo_0.jpg"
  description: string,  // Image description
  position: [x, y, z],  // 3D coordinates
  isHighlighted: bool,  // Opacity based on search
  xRayMode: bool,       // Show description
  onClick: function     // Selection handler
}
```

#### Sidebar.jsx (Image List)
**Purpose:** Scrollable list of all images

**Features:**
- Slide in/out animation
- Thumbnail grid
- Click to select image
- Close button

**Styling:**
```css
.sidebar {
  position: fixed;
  right: 0;
  top: 0;
  width: 300px;
  transform: translateX(100%); /* Hidden */
}
.sidebar.open {
  transform: translateX(0); /* Visible */
}
```

---

## State Management

### Zustand Store (store.js)

**State Schema:**
```javascript
{
  // Initialization
  didInit: false,              // Has data been loaded?

  // Image Data
  images: null,                // Array of {id, description}

  // Layout
  layout: 'sphere',            // 'sphere' | 'grid'
  layouts: null,               // {sphere: {...}, grid: {...}}
  nodePositions: null,         // Current 3D positions

  // Search Results
  highlightNodes: null,        // Array of highlighted image IDs
  caption: null,               // AI commentary string
  isFetching: false,           // Loading state

  // UI State
  isSidebarOpen: false,        // Sidebar visibility
  xRayMode: false,             // Show descriptions
  targetImage: null,           // Selected image object
  resetCam: false              // Camera reset trigger
}
```

### Actions (actions.js)

All state mutations happen through actions:

```javascript
import useStore from './store.js'

// Initialize app - loads data from JSON files
export async function init() {
  const metaRes = await fetch('/meta.json')
  const images = await metaRes.json()

  const sphereRes = await fetch('/sphere.json')
  const gridRes = await fetch('/umap-grid.json')
  const layouts = { sphere: await sphereRes.json(), grid: await gridRes.json() }

  const nodePositions = layouts.sphere // Start with sphere

  useStore.setState({ didInit: true, images, layouts, nodePositions })
}

// Send search query to AI
export async function sendQuery(query) {
  useStore.setState({ isFetching: true })

  const response = await queryLlm(query) // Call Gemini API
  const { filenames, commentary } = response

  useStore.setState({
    highlightNodes: filenames,
    caption: commentary,
    isFetching: false
  })
}

// Clear search results
export function clearQuery() {
  useStore.setState({
    highlightNodes: null,
    caption: null,
    targetImage: null
  })
}

// Switch layout (sphere ↔ grid)
export function setLayout(newLayout) {
  const { layouts } = useStore.getState()
  const nodePositions = layouts[newLayout]
  useStore.setState({ layout: newLayout, nodePositions })
}

// Select an image (animate camera to it)
export function setTargetImage(image) {
  useStore.setState({ targetImage: image })
}

// Toggle sidebar visibility
export function toggleSidebar() {
  const { isSidebarOpen } = useStore.getState()
  useStore.setState({ isSidebarOpen: !isSidebarOpen })
}

// Set X-ray mode
export function setXRayMode(enabled) {
  useStore.setState({ xRayMode: enabled })
}
```

### State Update Pattern

**Always use Zustand setState:**
```javascript
// ✅ Correct
useStore.setState({ isFetching: true })

// ❌ Wrong - direct mutation
store.isFetching = true
```

**For complex updates, use Immer:**
```javascript
import { produce } from 'immer'

useStore.setState(
  produce(draft => {
    draft.images.push(newImage)
  })
)
```

---

## Working with the 3D Scene

### Three.js / React Three Fiber Basics

#### Canvas Setup
```javascript
<Canvas
  camera={{ position: [0, 0, 5], fov: 50 }}
  gl={{ antialias: true }}
>
  <SceneContent />
</Canvas>
```

#### Accessing Three.js Internals
```javascript
import { useThree, useFrame } from '@react-three/fiber'

function SceneContent() {
  const { camera, gl, scene } = useThree() // Access Three.js objects

  useFrame(({ clock }) => {
    // Runs every frame (60 fps)
    camera.rotation.y = Math.sin(clock.getElapsedTime())
  })
}
```

### Layout System

**Two layouts are pre-computed:**

1. **Sphere Layout** (`sphere.json`)
   - Images arranged on sphere surface
   - Coordinates in 3D space [x, y, z]
   - Normalized 0-1 range, scaled to fit scene

2. **Grid Layout** (`umap-grid.json`)
   - UMAP dimensionality reduction to 2D
   - Coordinates [x, y], z = 0
   - Arranged in flat grid

**Switching Layouts:**
```javascript
// User clicks "grid" button
actions.setLayout('grid')

// In PhotoViz.jsx, positions animate smoothly
<PhotoNode
  position={position} // Animates via framer-motion-3d
/>
```

### Camera Controls

**TrackballControls** from `@react-three/drei`:
```javascript
<TrackballControls
  ref={controlsRef}
  rotateSpeed={5}
  zoomSpeed={1.2}
  panSpeed={0.8}
  noPan={false}
  noZoom={false}
  noRotate={false}
  staticMoving={false}
  dynamicDampingFactor={0.2}
/>
```

**Auto-Rotation Logic:**
```javascript
const [isInteracting, setIsInteracting] = useState(false)

// Pause auto-rotation during interaction
useEffect(() => {
  const controls = controlsRef.current
  controls.addEventListener('start', () => setIsInteracting(true))
  controls.addEventListener('end', () => setIsInteracting(false))
}, [])

// Rotate camera when idle
useFrame(() => {
  if (!isInteracting && !targetImage) {
    camera.position.applyAxisAngle(upVector, 0.001) // Slow rotation
  }
})
```

### Billboard Images

**PhotoNode uses Billboard to always face camera:**
```javascript
<Billboard position={position}>
  <mesh>
    <planeGeometry args={[1, 1]} />
    <meshBasicMaterial map={texture} transparent opacity={opacity} />
  </mesh>
  {xRayMode && <Text>{description}</Text>}
</Billboard>
```

### Animation Patterns

**Framer Motion 3D** for smooth transitions:
```javascript
import { motion } from 'framer-motion-3d'

<motion.group
  position={position}
  animate={{ opacity: isHighlighted ? 1 : 0.1 }}
  transition={{ duration: 0.5 }}
>
  <Billboard>...</Billboard>
</motion.group>
```

---

## AI Integration

### Gemini API (llm.js)

**API Call Pattern:**
```javascript
import { GoogleGenerativeAI } from '@google/genai'

const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY)

export async function queryLlm(query) {
  const model = genAI.getGenerativeModel({ model: 'gemini-2.0-flash-exp' })

  const prompt = queryPrompt(query) // Build prompt with image corpus

  const result = await model.generateContent(prompt)
  const responseText = result.response.text()

  // Parse JSON response
  const json = JSON.parse(responseText.replace(/```json\n?|\n?```/g, ''))

  return {
    filenames: json.filenames,    // Array of matching image IDs
    commentary: json.commentary   // AI-generated caption
  }
}
```

### Prompt Engineering (prompts.js)

**Prompt Structure:**
```javascript
export function queryPrompt(query) {
  const store = useStore.getState()
  const corpus = store.images.map(img => ({
    filename: img.id,
    description: img.description
  }))

  return `You are an AI assistant helping users search images.

User query: "${query}"

Image corpus:
${JSON.stringify(corpus, null, 2)}

Instructions:
1. Find images matching the query based on descriptions
2. Return JSON: { "filenames": [...], "commentary": "..." }
3. Commentary must be ≤25 words, natural tone
4. Return ALL matches, not just top results

Example output:
{
  "filenames": ["photo_0.jpg", "photo_5.jpg"],
  "commentary": "I found 2 winter scenes with snow and ice."
}
`
}
```

### Response Handling

**Expected JSON format:**
```json
{
  "filenames": ["photo_12.jpg", "photo_34.jpg", "photo_56.jpg"],
  "commentary": "Got it. Here are 3 images showing circular shapes."
}
```

**Error Handling:**
```javascript
// Current implementation has minimal error handling
// TODO: Add try/catch and user-facing error messages

try {
  const response = await queryLlm(query)
} catch (error) {
  console.error('AI search failed:', error)
  // Should show error message to user
}
```

---

## Common Tasks & Recipes

### Adding a New Layout

1. **Create layout data file:**
```json
// public/custom-layout.json
{
  "photo_0.jpg": [0.5, 0.5, 0.0],
  "photo_1.jpg": [0.6, 0.4, 0.1],
  ...
}
```

2. **Load in actions.js:**
```javascript
// In init() function
const customRes = await fetch('/custom-layout.json')
const customLayout = await customRes.json()

const layouts = {
  sphere: sphereData,
  grid: gridData,
  custom: customLayout // Add new layout
}
```

3. **Add UI button in App.jsx:**
```javascript
<button onClick={() => actions.setLayout('custom')}>
  Custom
</button>
```

### Adding a New Image

1. **Add image metadata to `public/meta.json`:**
```json
{
  "id": "photo_435.jpg",
  "description": "A new image description"
}
```

2. **Add coordinates to layout files:**
```json
// public/sphere.json
{
  "photo_435.jpg": [0.5, 0.5, 0.5]
}

// public/umap-grid.json
{
  "photo_435.jpg": [0.5, 0.5]
}
```

3. **Ensure image is accessible:**
- Image URL is constructed as: `https://lh3.googleusercontent.com/d/${id}`
- Or update PhotoNode.jsx to use different URL pattern

### Changing AI Model

```javascript
// In llm.js, change model name:
const model = genAI.getGenerativeModel({
  model: 'gemini-1.5-pro' // Use different model
})
```

Available models:
- `gemini-2.0-flash-exp` (current, fastest)
- `gemini-1.5-pro` (more accurate)
- `gemini-1.5-flash` (balanced)

### Customizing Styles

**Global styles in `index.css`:**
```css
/* Change background color */
body {
  background: #111; /* Dark theme */
}

/* Change accent color */
.layout-button {
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

/* Hover states */
.layout-button:hover {
  background: rgba(255, 255, 255, 0.2);
}
```

### Adding a New Component

1. **Create component file:**
```javascript
// NewComponent.jsx
import { useState } from 'react'
import useStore from './store.js'

export default function NewComponent({ prop }) {
  const stateValue = useStore(state => state.value)

  return (
    <div className="new-component">
      {prop} - {stateValue}
    </div>
  )
}
```

2. **Add styles to index.css:**
```css
.new-component {
  /* styles */
}
```

3. **Import and use in App.jsx:**
```javascript
import NewComponent from './NewComponent.jsx'

function App() {
  return (
    <div>
      <NewComponent prop="value" />
    </div>
  )
}
```

---

## Testing Guidelines

### Currently No Tests

The project currently has no test suite. When adding tests:

### Recommended Test Stack
```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom
```

### Example Test Structure

**Test actions.js:**
```javascript
// actions.test.js
import { describe, it, expect, beforeEach } from 'vitest'
import { init, setLayout } from './actions.js'
import useStore from './store.js'

describe('actions', () => {
  beforeEach(() => {
    useStore.setState(useStore.getInitialState())
  })

  it('should initialize with image data', async () => {
    await init()
    const { images, didInit } = useStore.getState()
    expect(didInit).toBe(true)
    expect(images).toHaveLength(434)
  })

  it('should switch layouts', () => {
    setLayout('grid')
    const { layout } = useStore.getState()
    expect(layout).toBe('grid')
  })
})
```

**Test components:**
```javascript
// PhotoNode.test.jsx
import { describe, it, expect } from 'vitest'
import { render, screen } from '@testing-library/react'
import PhotoNode from './PhotoNode.jsx'

describe('PhotoNode', () => {
  it('should render image', () => {
    render(
      <PhotoNode
        id="photo_0.jpg"
        description="Test description"
        position={[0, 0, 0]}
        isHighlighted={true}
        xRayMode={false}
        onClick={() => {}}
      />
    )
    // Assertions...
  })
})
```

### Test Coverage Goals
- **Unit tests:** All functions in actions.js, llm.js
- **Component tests:** All React components
- **Integration tests:** Full user flows (search, layout switch)
- **E2E tests:** Browser automation with Playwright

---

## Important Gotchas

### 1. API Key Must Be Set

```bash
# Without this, AI search will fail silently
echo "GEMINI_API_KEY=your_key" > .env.local
```

### 2. Mixed JS/TS Codebase

- Most files are `.jsx` (JavaScript with JSX)
- Only config files are `.ts` or `.tsx`
- Don't assume TypeScript types exist
- When converting to TS, rename `.jsx` → `.tsx`

### 3. State Access in Actions

```javascript
// ✅ Correct - use getState()
const { images } = useStore.getState()

// ❌ Wrong - can't use hooks outside components
const images = useStore(state => state.images)
```

### 4. Three.js Coordinate System

- Y-axis is UP (not Z)
- Coordinates in layout files are normalized 0-1
- Need to scale to scene size (typically -5 to 5)

```javascript
// PhotoViz.jsx scales positions
const scaledPosition = [
  (pos[0] - 0.5) * 10,  // Scale X
  (pos[1] - 0.5) * 10,  // Scale Y
  (pos[2] - 0.5) * 10   // Scale Z
]
```

### 5. Image URLs

Images are loaded from Google Drive CDN:
```javascript
const imageUrl = `https://lh3.googleusercontent.com/d/${id}`
```

If images don't load:
- Check network tab for 403/404 errors
- Verify image IDs in meta.json are correct
- Consider hosting images on your own CDN

### 6. Auto-Rotation Momentum

Auto-rotation continues based on last interaction velocity:
```javascript
// If users find this disorienting, can disable:
const [rotationSpeed, setRotationSpeed] = useState(0) // Set to 0
```

### 7. Zustand DevTools

```javascript
// store.js doesn't have DevTools enabled
// To add:
import { devtools } from 'zustand/middleware'

const useStore = create(
  devtools((set) => ({ /* state */ }))
)
```

### 8. Layout Switch Performance

Switching layouts animates all 434 images simultaneously:
- Uses framer-motion-3d for smooth transitions
- Can be CPU intensive on older hardware
- Consider adding "reduced motion" preference

### 9. Search Results Are Additive

```javascript
// Clear previous search before new one:
actions.clearQuery()
actions.sendQuery(newQuery)
```

### 10. No Error Boundaries

If a component throws an error, entire app crashes:
```javascript
// TODO: Add React Error Boundary in App.jsx
```

---

## File Reference

### Source Files

#### App.jsx
- **Lines:** 124
- **Purpose:** Main application UI container
- **Key Functions:** `handleSearch()`, `handleClear()`
- **Dependencies:** React, Zustand, actions.js

#### PhotoViz.jsx
- **Lines:** 348
- **Purpose:** 3D scene management and camera controls
- **Key Components:** `SceneContent` (inner component)
- **Dependencies:** React, Three.js, React Three Fiber, Drei

#### PhotoNode.jsx
- **Lines:** 73
- **Purpose:** Individual image billboard in 3D space
- **Key Features:** Billboard, texture loading, X-ray mode
- **Dependencies:** React, Three.js, Fiber, Drei, framer-motion-3d

#### Sidebar.jsx
- **Lines:** 51
- **Purpose:** Scrollable list of all images
- **Key Features:** Slide animation, thumbnails, click handlers
- **Dependencies:** React, Zustand

#### index.tsx
- **Lines:** 8
- **Purpose:** React DOM entry point
- **Mounts:** `<App />` to `#root`

#### store.js
- **Lines:** 27
- **Purpose:** Zustand state store definition
- **State:** 11 state variables (see State Management section)
- **Dependencies:** Zustand, auto-selectors

#### actions.js
- **Lines:** 126
- **Purpose:** All state mutations and business logic
- **Functions:** `init()`, `sendQuery()`, `clearQuery()`, `setLayout()`, etc.
- **Dependencies:** store.js, llm.js, prompts.js

#### llm.js
- **Lines:** 71
- **Purpose:** Gemini API integration
- **Key Function:** `queryLlm(query)`
- **Dependencies:** @google/genai

#### prompts.js
- **Lines:** 16
- **Purpose:** LLM prompt templates
- **Key Function:** `queryPrompt(query)`
- **Dependencies:** store.js

### Configuration Files

#### package.json
- **Purpose:** NPM dependencies and scripts
- **Scripts:** `dev`, `build`, `preview`
- **Dependencies:** 16 production + 4 dev packages

#### tsconfig.json
- **Purpose:** TypeScript compiler configuration
- **Target:** ES2022
- **Module:** ESNext
- **JSX:** react-jsx

#### vite.config.ts
- **Purpose:** Vite build configuration
- **Port:** 3000
- **Features:** React plugin, path aliases, env variable exposure

#### .gitignore
- **Purpose:** Git ignore patterns
- **Ignores:** node_modules, dist, .env.local, IDE files

### Data Files

#### public/meta.json
- **Size:** 434+ entries
- **Format:** `[{ id: string, description: string }]`
- **Purpose:** Image descriptions corpus for AI search

#### public/sphere.json
- **Size:** 542 entries
- **Format:** `{ "photo_id.jpg": [x, y, z] }`
- **Purpose:** 3D sphere layout coordinates

#### public/umap-grid.json
- **Size:** 434 entries
- **Format:** `{ "photo_id.jpg": [x, y] }`
- **Purpose:** 2D grid layout coordinates

### Style Files

#### index.css
- **Lines:** 316
- **Purpose:** Global styles and theme
- **Theme:** Dark mode (#111 background)
- **Fonts:** Google Sans Display, Google Sans Mono
- **Icons:** Material Symbols

#### index.html
- **Purpose:** HTML template
- **Entry:** `/index.tsx`
- **CDN:** esm.sh for ES modules

---

## Quick Reference Commands

```bash
# Development
npm run dev              # Start dev server on :3000
npm run build            # Build for production → dist/
npm run preview          # Preview production build

# Initialization
npm install              # Install dependencies
cp .env.local.example .env.local  # (Create .env.local manually)

# Debugging
# Check console for errors
# Use React DevTools
# Use Three.js Inspector chrome extension
```

---

## Best Practices for AI Assistants

When working on this codebase:

1. **Always check UPDATES.md** for current project status
2. **Use existing patterns** - follow the conventions in this file
3. **Test in browser** - run `npm run dev` and verify changes
4. **Maintain state consistency** - use Zustand actions, not direct mutations
5. **Preserve 3D performance** - be mindful of render loops and animations
6. **Document changes** - update this file if you add new patterns
7. **Consider mobile** - test responsive behavior (currently desktop-focused)
8. **Handle errors gracefully** - add try/catch and user feedback
9. **Keep it simple** - this is a small app, avoid over-engineering
10. **Prioritize UX** - smooth animations and responsive feedback are key

---

## Common Questions

### Q: Why are components .jsx instead of .tsx?
**A:** Initial development prioritized speed over type safety. Can migrate to TypeScript incrementally.

### Q: Why Zustand instead of Redux/Context?
**A:** Zustand is lightweight, simple, and perfect for this app size. No boilerplate needed.

### Q: Can I add more image layouts?
**A:** Yes! Just create a new JSON file with coordinates and load it in `init()`.

### Q: How do I change the AI model?
**A:** Edit `llm.js` and change the model name in `getGenerativeModel()`.

### Q: Can I use a different AI provider (OpenAI, Anthropic)?
**A:** Yes, but you'll need to rewrite `llm.js` to match their API format.

### Q: Why is performance slow with many images?
**A:** 434 animated Three.js billboards is intensive. Consider:
- Reduce image count
- Add LOD (Level of Detail)
- Implement frustum culling
- Use instanced meshes

### Q: How do I deploy this?
**A:**
1. `npm run build`
2. Upload `dist/` to any static host (Vercel, Netlify, Cloudflare Pages)
3. Set `GEMINI_API_KEY` in host environment variables
4. Ensure API calls are proxied to hide key from client

---

## Resources

- [React Three Fiber Docs](https://docs.pmnd.rs/react-three-fiber)
- [Three.js Docs](https://threejs.org/docs/)
- [Zustand Docs](https://docs.pmnd.rs/zustand)
- [Vite Docs](https://vite.dev/)
- [Gemini API Docs](https://ai.google.dev/docs)
- [UPDATES.md](./UPDATES.md) - Detailed project status

---

**Remember:** This is a creative, interactive visualization app. Prioritize user experience, smooth animations, and intuitive interactions above all else.

**Last Updated:** 2025-11-17 by Claude AI Assistant
