<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./img/header-dark.webp">
    <img src="./img/header-light.webp" width="100%" alt="Raffael Schaefer, software developer. Jelly sits on a keyboard between a crystal and a trilobite.">
  </picture>
</p>

I’m Raffael, a developer from Germany. I build desktop apps for Windows, macOS and Linux.

`TypeScript` `React` `Tauri` `Rust` `Go` `SQLite` `Three.js` `D3.js`

## <img src="./img/jelly.svg" width="28" align="top" alt=""> [Jelly](https://github.com/RaffaelSchaefer/jelly)

I built a 3D desktop pet for the LAN party at Umwelt-Campus Birkenfeld. A [GLSL shader](https://github.com/RaffaelSchaefer/jelly/blob/main/packages/jelly-scene/src/shaders/jelly.frag.glsl) gives Jelly its squishy shape in Three.js. The [Go server](https://github.com/RaffaelSchaefer/jelly/blob/main/apps/server/internal/movement/planner.go) keeps the pets in sync as they roam a shared map of the venue.

[Meet Jelly](https://raffaelschaefer.github.io/jelly/) · [Latest release](https://github.com/RaffaelSchaefer/jelly/releases/latest)

## <img src="./img/crystal-journey.svg" width="28" align="top" alt=""> [Crystal journey](https://github.com/RaffaelSchaefer/mineralDB)

Mineral collectors can map their finds and print labels that fit each specimen box. I wrote a [local MCP server in Rust](https://github.com/RaffaelSchaefer/mineralDB/blob/main/app/src-tauri/src/mcp.rs) that lets an AI assistant search the collection and suggest edits. The collector reviews each change before the app writes it to SQLite.

[Tour Crystal journey](https://raffaelschaefer.github.io/mineralDB/en/) · [Latest release](https://github.com/RaffaelSchaefer/mineralDB/releases/latest)

## <img src="./img/trilobitarium.svg" width="28" align="top" alt=""> [Trilobitarium](https://github.com/RaffaelSchaefer/Trilobitarium)

A fossil’s scientific name can change long after someone writes the label. Trilobitarium keeps the original name alongside the [current classification](https://github.com/RaffaelSchaefer/Trilobitarium/blob/main/app/src/fossils/taxonomy.ts). I use D3 to [draw contour lines](https://github.com/RaffaelSchaefer/Trilobitarium/blob/main/app/src/terrain/relief.ts) around each site from local elevation data.

[Tour Trilobitarium](https://raffaelschaefer.github.io/Trilobitarium/en/) · [Latest release](https://github.com/RaffaelSchaefer/Trilobitarium/releases/latest)

<details>
<summary>More experiments</summary>

- [Podcast LLM](https://github.com/RaffaelSchaefer/podcast-llm) turns documents into a two-host podcast using Python, LM Studio and Qwen3-TTS, all running locally.
- [Noise Art](https://github.com/RaffaelSchaefer/Noise-Art) is a JavaScript drawing tool for layering noise, gradients and patterns on an HTML canvas.

</details>
