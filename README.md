# thienlao

I write C++ and reverse engineer x64 binaries, mostly Source 2 stuff.

Things I've been working on:

- finding engine classes through the schema system and RTTI, pattern scanning, netvar change callbacks, walking the entity system
- D3D11 passes on top of the game's HDR target (post effects, material overrides, live previews)
- embedded V8 with a sandboxed API for scripts: timers, promises, permissions, a watchdog, per-call profiling
- an ImGui UI with a draggable HUD and a bridge into the game's own Panorama
- tracking frame hitches down to the exact call and thread

Mostly C++20, also C, HLSL, Python, Lua and JS/TS. Visual Studio, CMake, IDA Pro.
