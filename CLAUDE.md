# CLAUDE.md - AI Assistant Guide for Think-space

**Purpose:** This document provides AI assistants with comprehensive context about the Think-space codebase, including architecture, conventions, workflows, and best practices.

**Last Updated:** November 17, 2025

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture & Design Patterns](#architecture--design-patterns)
3. [Codebase Structure](#codebase-structure)
4. [Key Technologies & Libraries](#key-technologies--libraries)
5. [Development Conventions](#development-conventions)
6. [State Management](#state-management)
7. [AI Integration](#ai-integration)
8. [Component Guide](#component-guide)
9. [Data Flow](#data-flow)
10. [Common Tasks](#common-tasks)
11. [Testing Strategy](#testing-strategy)
12. [Gotchas & Pitfalls](#gotchas--pitfalls)
13. [Git Workflow](#git-workflow)

---

## Project Overview

### What is Think-space?

Think-space is an interactive 3D photo exploration application that combines WebGL visualization with AI-powered natural language search. Users can explore 434 curated images in either a sphere or grid layout, search using conversational queries, and receive AI-generated explanations.

### Core Value Proposition

- **Natural Language Search:** Find images by asking questions like "show me winter scenes"
- **3D Immersion:** Interactive WebGL-based visualization with smooth animations
- **AI-Powered:** Google Gemini 2.5 Flash provides semantic understanding and commentary

### Target Platform

Google AI Studio (cloud-hosted web application)

---

## Architecture & Design Patterns

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     User Interface                       │
│  (App.jsx - Main Container)                             │
└───────────┬─────────────────────────────┬───────────────┘
            │                             │
    ┌───────▼────────┐          ┌────────▼────────┐
    │   PhotoViz      │          │    Sidebar      │
    │  (3D Canvas)    │          │  (Image List)   │
    └───────┬────────┘          └─────────────────┘
            │
    ┌───────▼────────┐
    │   PhotoNode    │
    │ (Individual    │
    │    Photos)     │
    └────────────────┘

┌─────────────────────────────────────────────────────────┐
│              State Management (Zustand)                  │
│  store.js - Centralized state with Immer                │
└───────────┬─────────────────────────────────────────────┘
            │
    ┌───────▼────────┐
    │   actions.js   │
    │  (Business     │
    │   Logic)       │
    └───────┬────────┘
            │
    ┌───────▼────────┐
    │    llm.js      │
    │  (Gemini AI)   │
    └────────────────┘
```

### Design Patterns Used

1. **Unidirectional Data Flow**
   - State → Components → User Actions → State Updates
   - Zustand provides reactive updates
   - No direct DOM manipulation

2. **Container/Presentational Pattern**
   - `App.jsx` - Container with logic
   - `PhotoNode.jsx`, `Sidebar.jsx` - Presentational components
   - Clear separation of concerns

3. **Centralized State Management**
   - Single Zustand store (store.js)
   - All state mutations through actions (actions.js)
   - Immer for immutable updates

4. **Dependency Injection**
   - Actions receive `get()` and `set()` from Zustand
   - Testable business logic
   - Loose coupling

---

## Codebase Structure

### File Organization

```
Think-space/
├── 📁 Configuration
│   ├── vite.config.ts          # Build & dev server config
│   ├── tsconfig.json           # TypeScript settings
│   ├── package.json            # Dependencies & scripts
│   └── index.html              # Entry HTML with import maps
│
├── 📁 Application Entry
│   ├── index.tsx               # React root (8 lines)
│   └── index.css               # Global styles (317 lines)
│
├── 📁 Components (React/JSX)
│   ├── App.jsx                 # Main app container (124 lines)
│   ├── PhotoViz.jsx            # 3D visualization (348 lines)
│   ├── PhotoNode.jsx           # Individual photo (73 lines)
│   └── Sidebar.jsx             # Image list UI (51 lines)
│
├── 📁 State & Logic
│   ├── store.js                # Zustand store (27 lines)
│   └── actions.js              # Business logic (126 lines)
│
├── 📁 AI Integration
│   ├── llm.js                  # Gemini client (71 lines)
│   └── prompts.js              # Prompt templates (16 lines)
│
├── 📁 Static Data (public/)
│   ├── meta.json               # 434 image metadata entries
│   ├── sphere.json             # 3D sphere layout (542 lines)
│   └── umap-grid.json          # Grid layout (434 lines)
│
└── 📁 Documentation
    ├── README.md               # Setup instructions
    ├── UPDATES.md              # Project status report
    └── CLAUDE.md               # This file (AI assistant guide)
```

### Import Strategy

- **ESM Modules:** All code uses ES6 imports/exports
- **Import Maps:** Dependencies loaded from esm.sh CDN (see index.html)
- **Path Aliases:** `@/` maps to project root (vite.config.ts)

---

## Key Technologies & Libraries

### Core Stack

| Technology | Version | Purpose | Key Files |
|------------|---------|---------|-----------|
| **React** | 19.1.0 | UI framework | All .jsx files |
| **Three.js** | 0.176.0 | 3D graphics | PhotoViz.jsx, PhotoNode.jsx |
| **@react-three/fiber** | 9.1.2 | React renderer for Three.js | PhotoViz.jsx |
| **@react-three/drei** | 10.0.7 | Three.js helpers | PhotoViz.jsx (Billboard, TrackballControls) |
| **Zustand** | 5.0.4 | State management | store.js, actions.js |
| **Framer Motion 3D** | 11.18.2 | 3D animations | PhotoViz.jsx |
| **@google/genai** | 0.12.0 | Gemini AI SDK | llm.js |
| **Vite** | 6.2.0 | Build tool | vite.config.ts |
| **TypeScript** | 5.8.2 | Type checking | tsconfig.json |

### Library Usage Patterns

#### React Three Fiber (R3F)
```jsx
// Declarative 3D scene using React components
<Canvas>
  <MotionGroup position={[x, y, z]}>
    <Billboard>
      <mesh>
        <planeGeometry />
        <meshBasicMaterial map={texture} />
      </mesh>
    </Billboard>
  </MotionGroup>
</Canvas>
```

#### Zustand with Immer
```javascript
// Immutable state updates with produce()
export const useStore = create(immer((set, get) => ({
  images: [],
  setImages: (images) => set(produce(draft => {
    draft.images = images;
  }))
})));
```

#### Framer Motion 3D
```jsx
// Smooth animations with physics-based easing
<MotionGroup
  animate={{ position: targetPosition }}
  transition={{ type: "spring", duration: 0.8 }}
/>
```

---

## Development Conventions

### Code Style

1. **File Naming**
   - React components: PascalCase (e.g., `PhotoNode.jsx`)
   - Utilities: camelCase (e.g., `actions.js`, `store.js`)
   - Configuration: kebab-case (e.g., `vite.config.ts`)

2. **Component Structure**
   ```jsx
   // 1. Imports
   import React from 'react';
   import { useStore } from './store';

   // 2. Component definition
   export function ComponentName({ prop1, prop2 }) {
     // 3. Hooks
     const state = useStore();

     // 4. Handlers
     const handleClick = () => { ... };

     // 5. Render
     return ( ... );
   }
   ```

3. **State Management**
   - Never mutate state directly
   - Always use actions from actions.js
   - Use `useStore` hook with selectors

4. **Comments**
   - Minimal inline comments (code should be self-documenting)
   - Comments for complex algorithms only
   - TODO comments for incomplete features

### Environment Variables

**Required:**
- `GEMINI_API_KEY` - Google Gemini API key

**Configuration:**
- Create `.env.local` in project root
- Never commit `.env.local` (in .gitignore)
- Vite exposes vars via `import.meta.env.GEMINI_API_KEY`

**Example .env.local:**
```
GEMINI_API_KEY=your_api_key_here
```

### Running the Application

```bash
# Install dependencies
npm install

# Start dev server (http://localhost:3000)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

---

## State Management

### Store Schema (store.js)

```javascript
{
  images: [],              // Array of image objects
  layout: 'sphere',        // 'sphere' | 'grid'
  nodePositions: {},       // { [filename]: [x, y, z] }
  highlightNodes: [],      // Array of filenames (search results)
  targetImage: null,       // Focused image object or null
  caption: '',             // AI-generated commentary
  xRayMode: false,         // Show/hide descriptions
  isFetching: false,       // Loading state for AI queries
  isSidebarOpen: true      // Sidebar visibility
}
```

### Actions API (actions.js)

| Action | Parameters | Purpose |
|--------|-----------|---------|
| `init()` | none | Load metadata and initialize layouts |
| `setLayout()` | `layout: 'sphere' \| 'grid'` | Switch visualization layout |
| `sendQuery()` | `query: string` | Send search query to AI |
| `clearQuery()` | none | Reset search results |
| `setTargetImage()` | `image: object \| null` | Focus on specific image |
| `toggleSidebar()` | none | Show/hide sidebar |

### Usage in Components

```javascript
// Access state
const images = useStore.use.images();
const layout = useStore.use.layout();

// Call actions
import { setLayout, sendQuery } from './actions';

// In event handlers
<button onClick={() => setLayout('grid')}>Grid View</button>
<input onChange={(e) => sendQuery(e.target.value)} />
```

---

## AI Integration

### Gemini API (llm.js)

**Model:** `gemini-2.0-flash-exp`
**Thinking Budget:** 0 (fast responses)

#### Key Function: `queryLlm(prompt)`

```javascript
// Send prompt to Gemini
const response = await queryLlm(promptText);
// Returns: string (expected to be JSON)
```

**Error Handling:**
- Throws on API errors
- Caller must handle exceptions
- No retry logic implemented

### Prompt Engineering (prompts.js)

**Template Structure:**
```
You are a helpful assistant...
Here is the image corpus: [JSON array of images]
User query: "{query}"

Return JSON:
{
  "filenames": ["img1.jpg", "img2.jpg"],
  "commentary": "Casual explanation (max 25 words)"
}
```

**Important:** AI responses may be wrapped in markdown code blocks:
```json
{...}
```

**Parsing:** actions.js uses string replacement to clean responses (line 67)

---

## Component Guide

### App.jsx (Main Container)

**Responsibilities:**
- Initialize app on mount (`useEffect` → `init()`)
- Render PhotoViz and Sidebar
- Manage keyboard shortcuts
- Responsive layout

**Key Features:**
- `useEffect(() => { init(); }, [])` - Load data on startup
- Auto-rotation timeout (commented out)
- Keyboard listener for shortcuts

### PhotoViz.jsx (3D Canvas)

**Responsibilities:**
- Render Three.js scene
- Manage camera and controls
- Animate layout transitions
- Handle auto-rotation

**Structure:**
```jsx
<Canvas>
  <TrackballControls />  {/* Camera controls */}
  <MotionGroup>          {/* Animated container */}
    {images.map(img =>
      <PhotoNode key={img.filename} {...img} />
    )}
  </MotionGroup>
</Canvas>
```

**Animation System:**
- Uses Framer Motion 3D for smooth transitions
- Spring physics for natural movement
- Camera focus on image selection (lines 99-152)

**Performance:**
- 434 simultaneous rendered planes
- Lazy texture loading
- Billboard rendering (always face camera)

### PhotoNode.jsx (Individual Photos)

**Responsibilities:**
- Render single image as textured plane
- Load textures on demand
- Show/hide descriptions (X-ray mode)
- Handle click events

**Props:**
```javascript
{
  filename: string,
  name: string,
  description: string,
  url: string,
  position: [x, y, z]
}
```

**Features:**
- `useTexture` hook for async loading
- Fade-in animation on load
- Billboard component (faces camera)
- HTML overlay for descriptions

### Sidebar.jsx (Image List)

**Responsibilities:**
- Display scrollable list of images
- Highlight search results
- Handle image selection
- Show AI commentary

**Features:**
- Virtual scrolling candidate (currently renders all 434)
- Search result highlighting
- Click to focus image in 3D space
- Displays AI-generated caption

---

## Data Flow

### Application Lifecycle

```
1. App mounts
   └→ init() called
      ├→ Fetch /public/meta.json
      ├→ Fetch /public/sphere.json
      ├→ Fetch /public/umap-grid.json
      └→ Update store with data

2. User searches
   └→ sendQuery(query)
      ├→ Set isFetching = true
      ├→ Build prompt with image corpus
      ├→ Call queryLlm(prompt)
      ├→ Parse JSON response
      ├→ Update highlightNodes
      ├→ Update caption
      └→ Set isFetching = false

3. User changes layout
   └→ setLayout('grid')
      ├→ Update store.layout
      ├→ Update store.nodePositions
      └→ Framer Motion animates positions

4. User clicks image
   └→ setTargetImage(image)
      ├→ Update store.targetImage
      └→ PhotoViz animates camera
```

### Data Sources

1. **Image Metadata** (`/public/meta.json`)
   ```json
   [
     {
       "filename": "img_0001.jpg",
       "name": "Image Name",
       "description": "AI-generated description...",
       "url": "https://www.gstatic.com/aistudio/..."
     }
   ]
   ```

2. **Layout Positions** (`/public/sphere.json`, `/public/umap-grid.json`)
   ```json
   {
     "img_0001.jpg": [x, y, z],
     "img_0002.jpg": [x, y, z]
   }
   ```

---

## Common Tasks

### Adding a New Feature

1. **Plan the state changes**
   - What new state is needed? → Add to store.js
   - How will state update? → Add action to actions.js

2. **Implement the action**
   ```javascript
   export const myNewFeature = async () => {
     const { get, set } = useStore;
     set(produce(draft => {
       draft.newProperty = newValue;
     }));
   };
   ```

3. **Update UI**
   - Add UI elements to components
   - Connect to store with `useStore.use.property()`
   - Trigger actions on user interaction

4. **Test manually**
   - Start dev server: `npm run dev`
   - Verify functionality
   - Check browser console for errors

### Modifying the AI Behavior

**Location:** `prompts.js` and `llm.js`

1. **Change prompt template** (prompts.js)
   ```javascript
   export const buildSearchPrompt = (images, query) => {
     return `Your new prompt here...`;
   };
   ```

2. **Change model or parameters** (llm.js)
   ```javascript
   const model = genAI.getGenerativeModel({
     model: "gemini-2.0-flash-exp",
     generationConfig: {
       // Add parameters here
     }
   });
   ```

3. **Update response parsing** (actions.js:67-70)
   ```javascript
   const resJ = JSON.parse(res.replace('```json','').replace('```',''));
   ```

### Adding a New Layout

1. **Generate layout positions**
   - Create algorithm to position 434 photos
   - Output JSON: `{ "filename": [x, y, z], ... }`
   - Save to `/public/my-layout.json`

2. **Load layout in init()** (actions.js)
   ```javascript
   const myLayout = await fetch('/public/my-layout.json')
     .then(r => r.json());
   ```

3. **Add to state** (store.js)
   ```javascript
   nodePositionsMyLayout: {},
   ```

4. **Update setLayout()** (actions.js)
   ```javascript
   case 'my-layout':
     set(produce(draft => {
       draft.layout = 'my-layout';
       draft.nodePositions = draft.nodePositionsMyLayout;
     }));
     break;
   ```

5. **Add UI toggle** (App.jsx or new component)

### Debugging AI Queries

1. **Enable verbose logging** (actions.js)
   ```javascript
   console.log('Prompt sent:', prompt);
   console.log('Raw AI response:', res);
   console.log('Parsed JSON:', resJ);
   ```

2. **Test prompt manually**
   - Copy prompt from console
   - Test in Google AI Studio web UI
   - Verify JSON format

3. **Handle parsing errors**
   ```javascript
   try {
     const resJ = JSON.parse(cleanResponse(res));
   } catch (error) {
     console.error('Failed to parse AI response:', error);
     // Fallback behavior
   }
   ```

---

## Testing Strategy

### Current State

⚠️ **No tests currently exist** - Testing infrastructure needed

### Recommended Approach

1. **Unit Tests** (actions.js, llm.js)
   - Mock Zustand store
   - Mock fetch calls
   - Test business logic

   ```javascript
   // Example with Vitest
   import { describe, it, expect, vi } from 'vitest';
   import { sendQuery } from './actions';

   describe('sendQuery', () => {
     it('should update highlightNodes with search results', async () => {
       // Mock implementation
     });
   });
   ```

2. **Component Tests** (React Testing Library)
   - Render components
   - Simulate user interactions
   - Assert on DOM changes

   ```javascript
   import { render, screen, fireEvent } from '@testing-library/react';
   import Sidebar from './Sidebar';

   test('clicking image calls setTargetImage', () => {
     render(<Sidebar />);
     fireEvent.click(screen.getByText('Image Name'));
     // Assert action was called
   });
   ```

3. **Integration Tests**
   - Test full user flows
   - Mock AI API responses
   - Verify state changes propagate

4. **Visual Regression Tests** (Optional)
   - Capture screenshots of 3D scenes
   - Detect unintended visual changes
   - Use Percy or Chromatic

### Testing Tools to Install

```bash
npm install -D vitest @testing-library/react @testing-library/user-event
```

**Add to package.json:**
```json
"scripts": {
  "test": "vitest",
  "test:ui": "vitest --ui",
  "test:coverage": "vitest --coverage"
}
```

---

## Gotchas & Pitfalls

### 1. Brittle AI Response Parsing ⚠️

**Location:** `actions.js:67`

```javascript
const resJ = JSON.parse(res.replace('```json','').replace('```',''));
```

**Problem:** Assumes AI always wraps JSON in markdown code blocks

**Risk:** Parsing fails if response format changes

**Solution:**
```javascript
function parseAIResponse(response) {
  try {
    // Try direct parse first
    return JSON.parse(response);
  } catch (e) {
    // Try removing markdown
    const cleaned = response.replace(/```json|```/g, '').trim();
    return JSON.parse(cleaned);
  }
}
```

### 2. Auto-rotation Feature Commented Out ⚠️

**Location:** `PhotoViz.jsx:35`

```javascript
// setIsAutoRotating(true)  // Commented out
```

**Issue:** Feature implemented but disabled

**To enable:** Uncomment line 35 and test performance

### 3. Missing Environment Variables 🔴

**Symptom:** App fails on search with "API key not found"

**Solution:** Create `.env.local` with `GEMINI_API_KEY`

**Check:** Add validation in llm.js
```javascript
if (!import.meta.env.GEMINI_API_KEY) {
  throw new Error('GEMINI_API_KEY not configured');
}
```

### 4. No Error Boundaries 🔴

**Problem:** React errors crash entire app

**Solution:** Add error boundary component
```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  render() {
    if (this.state.hasError) {
      return <div>Something went wrong.</div>;
    }
    return this.props.children;
  }
}
```

### 5. Large Initial Data Load

**Issue:** Loading 434 images metadata on startup

**Current:** ~36KB JSON (acceptable)

**Future:** Consider pagination or lazy loading if dataset grows

### 6. Three.js Memory Leaks

**Risk:** Textures and geometries not disposed

**Check:** PhotoNode.jsx disposes textures correctly

**Best Practice:**
```javascript
useEffect(() => {
  return () => {
    texture?.dispose();
    geometry?.dispose();
  };
}, [texture, geometry]);
```

### 7. CDN Dependency Loading

**Strategy:** Import maps load from esm.sh

**Risk:** CDN downtime breaks app

**Mitigation:** Consider bundling for production reliability

---

## Git Workflow

### Branch Strategy

**Development Branch:** `claude/document-repo-status-01CbAMWfSTqKcJMFAMB5oDML`

**Rules:**
- All AI assistant work goes to `claude/*` branches
- Branch names include session ID
- Never push to `main` without review

### Commit Guidelines

**Format:**
```
type: Brief description

Optional longer explanation
```

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `style:` Formatting, no code change
- `refactor:` Code restructuring
- `test:` Adding tests
- `chore:` Build, dependencies

**Examples:**
```
feat: Add dark mode toggle
fix: Resolve JSON parsing error in AI responses
docs: Update CLAUDE.md with testing strategy
```

### Push Strategy

```bash
# Push to development branch
git push -u origin claude/document-repo-status-01CbAMWfSTqKcJMFAMB5oDML

# If push fails (network), retry with exponential backoff
# Retry delays: 2s, 4s, 8s, 16s (up to 4 retries)
```

---

## Quick Reference

### File Modification Guidelines

| File | When to Modify | Considerations |
|------|---------------|----------------|
| **store.js** | Adding new state | Keep flat, avoid nesting |
| **actions.js** | Adding business logic | Use Immer, keep pure |
| **llm.js** | Changing AI model/params | Update API key validation |
| **prompts.js** | Changing AI behavior | Test thoroughly |
| **PhotoViz.jsx** | 3D rendering changes | Watch performance |
| **App.jsx** | App-level features | Keep container lean |
| **index.css** | Styling changes | Use CSS variables |
| **vite.config.ts** | Build config | Test dev & prod builds |

### Common Debugging Commands

```bash
# Check environment variables
echo $GEMINI_API_KEY

# Clear node_modules and reinstall
rm -rf node_modules package-lock.json && npm install

# Build and check for errors
npm run build

# Check TypeScript errors (without building)
npx tsc --noEmit

# Find large files
du -h -d 1 | sort -h
```

### Performance Monitoring

```javascript
// Add to components for render tracking
useEffect(() => {
  console.log('Component rendered:', Date.now());
});

// Measure AI query time
const start = Date.now();
await queryLlm(prompt);
console.log('Query took:', Date.now() - start, 'ms');
```

---

## Conclusion

This codebase is **well-structured and maintainable**. Key strengths:
- Clear separation of concerns
- Modern React patterns
- Centralized state management
- Modular architecture

When making changes:
1. **Read existing code first** - Understand patterns before modifying
2. **Test thoroughly** - No automated tests yet, manual testing critical
3. **Update documentation** - Keep CLAUDE.md and UPDATES.md current
4. **Follow conventions** - Match existing code style
5. **Consider performance** - 434 rendered objects = watch for slowdowns

**Next Steps for AI Assistants:**
1. Read UPDATES.md for current project status
2. Review store.js and actions.js to understand state
3. Examine component structure in App.jsx
4. Check package.json for available scripts
5. Ask user about their specific goals

---

**Questions?** Refer to:
- **Setup:** README.md
- **Status:** UPDATES.md
- **Code:** Inline comments + this file
- **Issues:** Check browser console and terminal output

**Happy coding!** 🚀
