# Pixel Art Editor/Converter - Next.js App

## Tech Stack
- Next.js 15 (App Router), React 19, TypeScript
- Tailwind CSS 4, Zustand 5
- modern-gif for GIF export, nanoid for IDs

## Architecture
- **Two modes**: Editor (drawing/animation) + Converter (photo-to-pixel-art)
- **Zustand slices**: canvas, tool, layer, color, palette, animation, selection, history
- **Canvas engine**: OffscreenCanvas per layer, composited to visible canvas
- **Tool system**: Class-based tools (pencil, eraser, fill, line, rect, eyedropper, selection)
- **Dark Aseprite-style theme** via CSS variables + Tailwind

## Build Phases

### Phase 1: Project Setup + Layout Shell
1. Init Next.js with TypeScript + Tailwind
2. Dark theme CSS variables in globals.css
3. WorkspaceLayout, Menubar, Toolbar, StatusBar components
4. Landing page with Editor/Converter mode selection

### Phase 2: Canvas Core + Basic Drawing
5. Zustand store with canvas, tool, layer, color slices
6. PixelCanvas component with ImageData rendering
7. renderer.ts - layer compositing engine
8. useCanvasInteraction hook (mouse → pixel coords → tool dispatch)
9. PencilTool + EraserTool (Bresenham line drawing)

### Phase 3: Full Tool Suite + Color Panel
10. FillTool (flood fill), LineTool, RectTool, EyedropperTool
11. Toolbar UI with tool icons
12. ColorPanel with fg/bg color picker + recent colors
13. Grid overlay toggle

### Phase 4: Layer System
14. LayerPanel UI - add, delete, reorder, rename
15. Layer opacity sliders + visibility toggles
16. Multi-layer compositing in renderer
17. Merge down, duplicate layer

### Phase 5: Palettes
18. Built-in palettes data (NES, SNES, Genesis, Game Boy, CGA)
19. PalettePanel with selector + swatch grid
20. Palette restriction mode (snap colors when drawing)
21. Custom palette editor dialog

### Phase 6: Photo Converter
22. Converter page with drag-and-drop upload
23. Conversion pipeline: downscale → adjust → quantize → dither → upscale
24. Floyd-Steinberg + ordered dithering
25. Side-by-side preview (original vs pixelated)
26. "Send to Editor" bridge

### Phase 7: Animation
27. animationSlice - frames, playback state
28. Timeline component with frame thumbnails
29. Onion skinning overlay
30. Animation preview with play/pause

### Phase 8: Export + Polish
31. PNG export (single frame)
32. GIF export (animated, via modern-gif)
33. Spritesheet export
34. Keyboard shortcuts (B=pencil, E=eraser, G=fill, Ctrl+Z=undo, etc.)
35. Undo/redo system
36. Selection tool with copy/cut/paste
