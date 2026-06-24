# Awesome 2D Web Game Development [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source frameworks, libraries, tools, and resources for building 2D games in the browser.

Covering everything from full-featured engines and dedicated renderers to physics solvers, ECS architectures, networking, audio, asset pipelines, and UI integration — this list maps the modern HTML5/WebGL/WebGPU game development ecosystem.

---

## Contents

- [Engines & Frameworks](#engines--frameworks)
  - [Heavyweight / Full-Featured](#heavyweight--full-featured)
  - [Mid-Tier Frameworks](#mid-tier-frameworks)
  - [Visual & No-Code Engines](#visual--no-code-engines)
  - [Micro-Frameworks & Size-Coding](#micro-frameworks--size-coding)
- [Rendering](#rendering)
  - [Dedicated 2D Renderers](#dedicated-2d-renderers)
  - [Creative Coding & Vector](#creative-coding--vector)
  - [WebGPU Frontier](#webgpu-frontier)
- [Entity Component Systems (ECS)](#entity-component-systems-ecs)
- [Physics & Collision](#physics--collision)
  - [Rigid Body Engines](#rigid-body-engines)
  - [Collision Micro-Libraries](#collision-micro-libraries)
- [Pathfinding & Spatial Utilities](#pathfinding--spatial-utilities)
- [Multiplayer & Networking](#multiplayer--networking)
- [Audio](#audio)
  - [Playback & Spatial Audio](#playback--spatial-audio)
  - [Effects & Procedural Synthesis](#effects--procedural-synthesis)
- [Asset Pipelines & Tooling](#asset-pipelines--tooling)
  - [Map & Level Editors](#map--level-editors)
  - [Sprite & Texture Tools](#sprite--texture-tools)
- [Dialogue & Narrative](#dialogue--narrative)
- [UI Integration](#ui-integration)
- [Learning Resources](#learning-resources)

---

## Engines & Frameworks

### Heavyweight / Full-Featured

- **[Phaser](https://github.com/phaserjs/phaser)** ⭐ 39k+ — The industry-standard HTML5 game framework. Custom WebGL renderer with multi-texture batching, modular component-based architecture, and extensive documentation. Ideal for commercial web game studios.
- **[Godot Engine](https://github.com/godotengine/godot)** ⭐ 107k+ — Cross-platform engine with robust WebAssembly export for the browser. Write in GDScript or C#; game logic runs entirely outside the JS VM for massive CPU gains. Best for mid-core to hard-core web games.
- **[Cocos Creator](https://github.com/cocos/cocos-engine)** ⭐ 19k+ — TypeScript scripting over a high-performance C++ backend that compiles to WASM. Aggressively optimized for mobile web browsers, handling WebGL context loss and memory management.
- **[Babylon.js](https://github.com/BabylonJS/Babylon.js)** ⭐ 25k+ — Microsoft-backed 3D engine used for high-fidelity 2D via orthographic projection. Supports WebXR, WebGPU, normal mapping, and advanced shader materials on 2D sprites.
- **[PlayCanvas](https://github.com/playcanvas/engine)** ⭐ 14k+ — "Web-first" engine with a collaborative editor and Entity Component System backbone. WebGL2 + WebGPU support; instant deployment pipeline.

### Mid-Tier Frameworks

- **[MelonJS](https://github.com/melonjs/melonJS)** ⭐ 6.2k+ — Fresh, modern ES6 engine with native, deep-level integration with the Tiled map editor format. Auto-parses orthogonal and isometric tilemaps with collision geometry and Z-index layering.
- **[Excalibur.js](https://github.com/excaliburjs/Excalibur)** ⭐ 2.2k+ — TypeScript-first engine built for compile-time safety and large codebases. Actor-model lifecycle management, physics sleeping, and dedicated browser devtools extensions for Chrome and Firefox.
- **[Kaplay](https://github.com/kaplayjs/kaplay)** ⭐ 1k+ — Community successor to Kaboom.js. Composition-over-inheritance API: assemble game objects by stacking discrete behavior components. Ideal for game jams, prototyping, and education.
- **[Stage.js](https://github.com/piqnt/stage.js)** ⭐ 2.5k+ — Layout-driven 2D rendering engine that mimics DOM-like structural management for game elements.
- **[Kiwi.js](https://github.com/gamelab/kiwi.js)** ⭐ 1.4k+ — Mobile-performance-focused framework with CocoonJS wrappers for native AppStore publishing.
- **[ImpactJS](https://github.com/phoboslab/impact)** — Historically significant framework that demonstrated HTML5 could run fast action games on desktop and mobile.
- **[Crafty.js](https://github.com/craftyjs/Crafty)** — Component-based HTML5 game engine with an event-driven architecture.

### Visual & No-Code Engines

- **[GDevelop](https://github.com/4ian/GDevelop)** ⭐ 21k+ — Cross-platform, event-based visual programming engine. Generates optimized JavaScript using PixiJS as its rendering backend. No code required to build full games.
- **[ct.js](https://github.com/ct-js/ct-js)** — Open-source 2D engine for learning programming. Visual modular libraries and comprehensive documentation built around JavaScript game logic.

### Micro-Frameworks & Size-Coding

*Essential for the [Js13kGames](https://js13kgames.com/) competition (13KB ZIP limit) and playable ads.*

- **[LittleJS](https://github.com/KilledByAPixel/LittleJS)** — Zero-dependency engine with a WebGL2/Canvas2D hybrid renderer capable of 100k+ sprites at 60fps. Packs Box2D physics, particles, spatial audio, and a ZzFX sound generator into a minuscule footprint.
- **[Kontra.js](https://github.com/straker/kontra)** — Js13kGames staple. Bare-bones game loop, sprite management, collision math, and keyboard handling. Forces use of raw Canvas 2D API for complex rendering.
- **[Blacksmith 2D (Black)](https://github.com/nicktindall/cyclon.p2p)** — Highly optimized framework for the playable ad space, prioritizing extreme payload compression and rapid load times.
- **[js13k-2d](https://github.com/kutuluk/js13k-2d)** — A staggeringly small 2KB WebGL 2D sprite renderer built for extreme size constraints.
- **[Craters.js](https://github.com/nicktindall/cyclon.p2p)** — Compact engine for fast, modern HTML5 games without boilerplate.
- **[Hexi](https://github.com/kittykatattack/hexi)** — Makes pure JavaScript HTML5 game development intuitive without a compiled engine's overhead.

---

## Rendering

### Dedicated 2D Renderers

- **[PixiJS](https://github.com/pixijs/pixijs)** ⭐ 46k+ — The HTML5 Creation Engine. Abstracts WebGL/WebGPU complexity while delivering unmatched 2D rendering speed via automatic multi-texture batching, minimizing draw calls. Used as the rendering backend in GDevelop and many custom stacks. Now features native WebGPU support.

### Creative Coding & Vector

- **[p5.js](https://github.com/processing/p5.js)** — Client-side JavaScript platform based on Processing. Intuitive loop and drawing functions ideal for generative visuals, interactive art, and educational tools.
- **[Paper.js](https://github.com/paperjs/paper.js)** — "Swiss Army Knife of Vector Graphics Scripting." Mathematical scene graph based on Bezier curves for real-time SVG/vector path manipulation. Great for fluid, resolution-independent geometry.

### WebGPU Frontier

- **[2B2D](https://github.com/mrshll/2b2d)** — Emerging TypeScript 2D engine with zero external dependencies that renders exclusively via WebGPU. Inspired by the Rust Bevy engine; targets minimal overhead.
- **[Galacean Engine](https://github.com/galacean/engine)** — TypeScript interactive engine supporting 2D, 3D, and physics. Actively building on WebGL and glTF pipelines while preparing for full WebGPU adoption.
- **[LayaAir](https://github.com/layabox/LayaAir)** — Open-source 2D/3D engine engineered for extreme performance with a highly optimized rendering loop for complex games.
- **[Zogra](https://github.com/SardineFish/zogra-renderer)** — Simpler WebGL2 renderer for raw, low-level rendering needs.

---

## Entity Component Systems (ECS)

*The Data-Oriented Design alternative to deep OOP inheritance, offering superior cache locality and performance at scale.*

| Library | Storage | Optimization Focus | Stars |
|---|---|---|---|
| **[bitECS](https://github.com/NateTheGreatt/bitECS)** | TypedArrays (SoA) | Extreme memory locality, zero GC pauses | ⭐ 1.3k+ |
| **[ECSY](https://github.com/ecsyjs/ecsy)** | Standard Objects | Balanced, widely adopted | ⭐ 1.1k+ |
| **[miniplex](https://github.com/hmans/miniplex)** | Standard Objects | Ease of use, Developer Experience | ⭐ 900+ |
| **[Thyseus](https://github.com/JaimeGensler/thyseus)** | Archetypal Storage | Multithreading support | ⭐ 80+ |
| **micro-ecs** | Standard Objects | Fast query caching, ES6 syntax | — |

- **[bitECS](https://github.com/NateTheGreatt/bitECS)** — The pinnacle of JS ECS performance. Stores component data in contiguous `TypedArray` (Float32Array/Int32Array) buffers — Structs of Arrays — for CPU cache locality and zero garbage collection pauses. Can process hundreds of thousands of entities per frame.
- **[ECSY](https://github.com/ecsyjs/ecsy)** — Well-established, balanced ECS for JavaScript. Good entry point for developers new to the ECS pattern.
- **[miniplex](https://github.com/hmans/miniplex)** — "Gentle" entity manager focused on ease of use. Highly readable API for developers transitioning away from OOP.
- **[Thyseus](https://github.com/JaimeGensler/thyseus)** — Pushes the boundary with archetypal entity storage and multithreading support in TypeScript.

---

## Physics & Collision

### Rigid Body Engines

- **[Matter.js](https://github.com/liabru/matter-js)** ⭐ 18k+ — Native JavaScript 2D rigid body physics. Broad-phase (spatial grid) + narrow-phase (SAT) collision detection with impulse-based resolution. Highly modular and easy to integrate.
- **[Planck.js](https://github.com/piqnt/planck.js)** — Deterministic JavaScript port of the C++ Box2D engine. Guarantees identical floating-point results across V8 and SpiderMonkey — critical for **lockstep multiplayer** simulations.
- **[Box2D.ts](https://github.com/flyover/box2d.ts)** — TypeScript port of Box2D. Strictly typed alternative to Planck.js for the same deterministic physics requirements.
- **[p2.js](https://github.com/schteppe/p2.js)** — Native JS 2D rigid body engine known for handling complex constraints and vehicle physics.
- **[Ammo.js](https://github.com/kripken/ammo.js)** — WebAssembly port of the industry-standard Bullet physics engine. Used when 3D physics forces need to influence 2D planes.

### Collision Micro-Libraries

- **[SAT.js](https://github.com/jriecken/sat-js)** — Isolated Separating Axis Theorem (SAT) math for 2D collision detection. Works with abstract polygons and circles, enabling custom kinematic physics without a full dynamics solver.

---

## Pathfinding & Spatial Utilities

- **[EasyStar.js](https://github.com/nicktindall/cyclon.p2p)** — Asynchronous A* pathfinding. Performs route calculations off the critical path to prevent blocking the main UI thread.
- **[phaser-raycaster](https://github.com/wiserim/phaser-raycaster)** — Optimized raycasting plugin for Phaser. Maps native Phaser Game Objects and physics bodies into a spatial hash for 360° sweeps or cone-based casting. Powers dynamic 2D lighting, shadow mapping, and AI vision cones.
- **[Rexrainbow Plugins](https://github.com/rexrainbow/phaser3-rex-notes)** — Sprawling unofficial Phaser standard library with 100+ utilities. Standouts include a **Board** plugin supporting orthogonal, isometric, and hexagonal grids with built-in A* and Field of View (FOV).
- **[Simplify.js](https://github.com/mourner/simplify-js)** — High-performance polyline simplification. Reduces vertex counts in complex drawn shapes to optimize rendering speed.
- **[CindyJS](https://github.com/CindyJS/CindyJS)** — Framework for interactive mathematical content and visualizations.
- **[big.js](https://github.com/MikeMcl/big.js)** — Arbitrary-precision decimal arithmetic. Essential for incremental/clicker games where scores exceed JavaScript's safe integer limits.

---

## Multiplayer & Networking

### Authoritative Servers (TCP / WebSocket)

- **[Colyseus](https://github.com/colyseus/colyseus)** — Leading open-source Node.js multiplayer framework. Delta-state synchronization: broadcasts compressed binary patches of only *changed* values rather than full state. Ideal for turn-based, social, MMO, and slower-paced real-time games.
- **[Pomelo](https://github.com/NetEase/pomelo)** — Distributed Node.js game server framework for high-concurrency scenarios.
- **[Nakama](https://github.com/heroiclabs/nakama)** — Distributed server for social and multiplayer games with matchmaking, leaderboards, and IAP.

### UDP-like Networking (WebRTC DataChannels)

- **[Geckos.io](https://github.com/geckosio/geckos.io)** — Solves TCP Head-of-Line blocking by routing game traffic over **WebRTC DataChannels** (UDP under the hood) in a client-server topology. Enables unordered, unreliable transmission for fast-paced shooters and action games.
- **[Snapshot Interpolation](https://github.com/geckosio/snapshot-interpolation)** — Pairs with Geckos.io. Buffers server state snapshots and interpolates entity positions between them for smooth, jitter-free rendering even across variable network conditions.

---

## Audio

### Playback & Spatial Audio

- **[Howler.js](https://github.com/goldfire/howler.js)** ⭐ 23k+ — Most widely adopted audio library for web games. Automatic HTML5 `<audio>` fallback for mobile autoplay restrictions. **Audio Sprites** (single file, multiple time-stamped sounds) to minimize HTTP requests. Built-in 3D spatial audio with distance falloff.
- **[Tone.js](https://github.com/Tonejs/Tone.js)** — Web Audio API framework for interactive music sequences and generative loops directly in the browser.

### Effects & Procedural Synthesis

- **[Pizzicato.js](https://github.com/alemangui/pizzicato)** — Simplifies the Web Audio node graph for chaining real-time effects: Delay, Reverb, Flanger, Ping-Pong Delay, Quadrafuzz, and more.
- **[ZzFX](https://github.com/KilledByAPixel/ZzFX)** — Micro-synthesizer for Js13kGames and other size-constrained projects. Pass an array of numeric parameters; it generates a PCM waveform at runtime. Entire soundscapes in ~1KB of code.
- **[ZzFXM](https://github.com/keithclark/ZzFXM)** — Extends ZzFX to full music track generation.
- **[jsfxr](https://github.com/chr15m/jsfxr)** — HTML5 port of the classic sfxr retro sound effect generator.
- **[TinyMusic](https://github.com/kevincennis/TinyMusic)** — Minimalist music sequencer using the Web Audio API.
- **[Wad](https://github.com/rserota/wad)** / **[Tuna](https://github.com/Theodeus/tuna)** — Lightweight wrappers for Web Audio synthesis and effects.
- **[SoundBox](https://github.com/mbitsnbites/soundbox)** / **[Sonant-X](https://github.com/nicolas-van/sonant-x)** — Browser-based tracker-style composition tools for procedural in-game music.

---

## Asset Pipelines & Tooling

### Map & Level Editors

- **[Tiled](https://github.com/mapeditor/tiled)** ⭐ 11k+ — The open-source standard for orthogonal and isometric tile map creation. Outputs JSON describing tile coordinates, layers, custom properties, and collision geometry.
  - **[phaser3-tiled-parser](https://github.com/saucecode/phaser3-tiled-parser)** — Reads Tiled JSON and programmatically generates Phaser game objects.
- **[LDtk (Level Designer Toolkit)](https://github.com/deepnight/ldtk)** ⭐ 3k+ — Modern successor to Tiled. Focused on DX with auto-layers, entity definitions, and level hierarchies. Outputs highly structured JSON.
  - **[pixi-ldtk-loader](https://github.com/Inateno/pixi-ldtk-loader)** — Translates LDtk JSON directly into native PixiJS container objects and sprites.
  - **[LDtkLoader](https://github.com/Madour/LDtkLoader)** — C++ loader for LDtk files for WASM-compiled engines.

### Sprite & Texture Tools

- **[Pixelorama](https://github.com/Orama-Interactive/Pixelorama)** ⭐ 7k+ — Full-featured pixel art editor built on Godot. Exports native spritesheets with XML/JSON animation frame data.
- **[Aseprite](https://github.com/aseprite/aseprite)** — Industry-standard pixel art and animation tool (source available). Dominant in professional pixel art workflows.
- **[Piskel](https://github.com/juliandescottes/piskel)** — Free, web-based pixel art and animation editor.
- **[Stipple Effect](https://github.com/jbunke/stipple-effect)** — Java-based pixel art tool with complex animation scripting support.
- **[AutoTileGen](https://github.com/Bertram25/OpenMW)** — Automatic 2D terrain tile generation.
- **[Material Maker](https://github.com/RodZill4/material-maker)** — Godot-based procedural texture generation tool.
- **[Overlap2D](https://github.com/UnderwaterApps/overlap2d)** — UI and level editor for 2D games.

---

## Dialogue & Narrative

- **[YarnSpinner](https://github.com/YarnSpinnerTool/YarnSpinner)** — Powerful open-source DSL for branching dialogue trees with state variables. The standard for narrative-heavy games.
  - **[YarnSpinner-Unity](https://github.com/YarnSpinnerTool/YarnSpinner-Unity)** — Official Unity integration.
  - **[YarnSpinner-Godot](https://github.com/YarnSpinnerTool/YarnSpinner-Godot)** — Official Godot integration.
- **[Bondage.js](https://github.com/hylyh/bondage.js)** — JavaScript runtime for Yarn syntax. Parses `.yarn` files into an AST, allowing JS engines to step through narrative nodes and execute embedded logic. Completely decoupled from any renderer.
- **[GDYarn](https://github.com/Madderate/GDYarn)** — Native GDScript implementation of the Yarn runtime for Godot.
- **[YarnEditor](https://github.com/YarnSpinnerTool/YarnEditor)** — Web-based visual editor for authoring Yarn dialogue files; bundled into GDevelop.

---

## UI Integration

*Bridging declarative web frameworks with immediate-mode WebGL game engines.*

- **[IonPhaser](https://github.com/proyecto26/ion-phaser)** — Custom web component that securely encapsulates Phaser, isolating the game engine's internal update loop from virtual DOM reconciliation cycles (React, Angular, Vue). Enables bidirectional data flow between DOM UI and WebGL game state.
- **[react-game-kit](https://github.com/FormidableLabs/react-game-kit)** — Provides React components for building 2D game loops and logic within the React ecosystem.
- **[minivents](https://github.com/allouis/minivents)** — Tiny event emitter for decoupled communication between HTML DOM UI layers and WebGL game state.

**CSS UI Component Libraries** (for out-of-game menus, lobbies, scoreboards):
- **[Flowbite Svelte](https://github.com/themesberg/flowbite-svelte)** / **[Skeleton](https://github.com/skeletonlabs/skeleton)** / **[Melt UI](https://github.com/melt-ui/melt-ui)** — Svelte component systems.
- **[Vue Design System](https://github.com/viljamis/vue-design-system)** — Component framework for Vue-based game UIs.

---

## Learning Resources

- **[Phaser 3 Examples](https://github.com/phaserjs/examples)** — Extensive official example library covering every Phaser 3 feature.
- **[Phaser Editor 2D](https://github.com/PhaserEditor2D/PhaserEditor2D-v3)** — Full IDE built specifically for HTML5 Phaser development.
- **[js13kGames Resources](https://js13kgames.github.io/resources/)** — Official resource list for the 13KB game jam, covering compression and micro-library strategies.
- **[Game Programming Patterns](https://gameprogrammingpatterns.com/)** — Free online book covering ECS, component systems, and other architectural patterns applicable to any engine.

---

## Contributing

Contributions welcome! Please read the [contribution guidelines](CONTRIBUTING.md) before submitting a PR. Ensure any library you add is:

- Open-source (MIT, Apache, BSD, or similar)
- Actively maintained (commit within the last 12 months, or historically significant)
- Relevant to **2D** game development targeting the browser

---

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.

## Community Resource Additions

<!-- Added 2026-06-24 by zlc000190 -->
- [Meccha Chameleon Art](https://mecchachameleon.art/) — Fan-made browser companion for Meccha Chameleon, a paint-based hide-and-seek Steam game. 50+ hiding spot atlas with color analysis, bilingual (EN/中文). GitHub awesome list: https://github.com/zlc000190/AwesomeMecchaChameleonHideSpot
