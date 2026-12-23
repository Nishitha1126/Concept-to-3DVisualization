# Concept-to-3D Visualization Intelligence

An interactive educational 3D visualization platform built with React, Three.js, and Vite. Search for a scientific, historical, natural, or architectural concept to explore a prebuilt model or generate a new primitive-based 3D blueprint.

## Features

- Search a library of prebuilt 3D concepts
- Interactive orbit, zoom, and pan controls
- Component highlighting and descriptions
- Light and dark themes
- Simple rendering mode
- Browser text-to-speech explanations
- Optional Google Gemini-generated models for concepts outside the built-in library
- Local caching of generated models

## Tech Stack

- React 19
- TypeScript
- Vite
- Three.js
- React Three Fiber and Drei
- Tailwind CSS

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Open the local URL printed by Vite, typically `http://localhost:5173`.

### Production Build

```bash
npm run build
```

The generated production files are written to `dist/`.

To preview the production build locally:

```bash
npm run preview
```

## Gemini API Configuration

AI generation is optional. Open the app's Settings panel and enter a Google Gemini API key to enable generation for concepts that are not available in the prebuilt library.

The key is stored in browser `localStorage`; it is not written to the project source or build configuration.

The app uses the Gemini `gemini-2.0-flash` model through the Google Generative Language API and asks it to return a JSON blueprint composed of supported Three.js primitive shapes.

## Available Concepts

The built-in concept library includes examples from physics, astronomy, biology, chemistry, geology, nature, architecture, and other categories. See `src/utils/conceptEngine.ts` for the model definitions.

## Project Structure

```text
src/
  App.tsx                     Main application interface
  components/
    Viewer3D.tsx              Three.js 3D scene and controls
  utils/
    aiModelGenerator.ts       Gemini generation and model validation
    conceptEngine.ts          Built-in concept database and search
    cn.ts                     Tailwind class-name helper
```
