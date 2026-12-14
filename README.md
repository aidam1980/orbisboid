# Orbisboid

<p align="center">
  <strong>Bringing Java to PlayStation 4 — one layer at a time.</strong>
  <br />
  An experimental project exploring the possibility of running <strong>Project Zomboid Build 42</strong> natively on PS4.
</p>

<p align="center">
  <a href="https://github.com/aidam1980/orbisboid">Repository</a> ·
  <a href="docs/PROJECT_STATUS_AND_HANDOFF.md">Project Handoff</a> ·
  <a href="docs/BUILD_GUIDE.md">Build Guide</a> ·
  <a href="docs/NEXT_STEPS.md">Roadmap</a>
</p>

---

## What is Orbisboid?

Orbisboid is an experimental compatibility and runtime project targeting the PlayStation 4.

The long-term goal is to run **Project Zomboid Build 42** directly on PS4 by combining:

- An Orbis-compatible Java 25 runtime.
- A native PS4 application capable of creating and hosting a JVM.
- A compatible graphics and windowing backend.
- Orbis-native replacements or ports for the game's required native libraries.

This is not a conventional game port. The project is being developed layer by layer, with each milestone tested independently.

## Current Progress

The Java runtime is working on real PS4 hardware. The graphics and game integration work is still in progress.

| Component | Status |
|---|---|
| Java 25 Runtime | ✅ Verified on PS4 |
| Native JVM Initialization | ✅ Verified on PS4 |
| Project Zomboid Class Loading | ✅ Verified on PS4 |
| LWJGL Version Initialization | ✅ Verified on PS4 |
| Piglet / EGL / GLES2 Foundation | 🧪 Compiles only |
| OpenCE / Mesa / RADV / Zink | 🧪 Research and preparation |
| GLFW / Desktop OpenGL Integration | ⏳ Not implemented |
| Project Zomboid Startup | ❌ Not tested |
| Actual Gameplay | ❌ Not tested |

**Important:** Loading the game's Java classes does not mean the game can start. No Project Zomboid window, menu, rendering, or gameplay has been demonstrated on PS4.

## Verified Milestones

### Java 25 on PS4

- Java 25.0.4-internal runs through the native Orbis runner.
- `JNI_CreateJavaVM` successfully initializes the JVM.
- Java smoke tests execute successfully.
- Runtime platform detection reports:
  - `os.name=Orbis`
  - `os.arch=amd64`

### Project Zomboid Class Compatibility

The following classes were successfully loaded on PS4 without triggering their static initialization:

- `zombie.gameStates.MainScreenState`
- `zombie.network.GameServer`
- `org.lwjgl.Version`

Reflection checks also succeeded.

### LWJGL

A separate diagnostic successfully initialized `org.lwjgl.Version` and reported:

```text
LWJGL_VERSION=3.4.1-snapshot
FINAL_STATUS=PASS
```

These results establish Java-side progress, not a working graphics backend.

## Architecture

The project is divided into several independent layers:

```text
┌─────────────────────────────────────┐
│         Project Zomboid             │
│            Java Layer               │
├─────────────────────────────────────┤
│         LWJGL / GLFW                │
│      Windowing & OpenGL             │
├─────────────────────────────────────┤
│      Orbis Graphics Backend         │
│       Mesa / RADV / Zink            │
├─────────────────────────────────────┤
│       OpenCE / PS4 Platform         │
│       VideoOut / Vulkan WSI         │
├─────────────────────────────────────┤
│         PlayStation 4               │
└─────────────────────────────────────┘
```

The Java runtime is already operational. The main technical challenge is establishing a compatible desktop OpenGL context and connecting it to LWJGL, followed by resolving the game's native dependencies.

The current graphics research focuses on an OpenCE-based PS4 frontend with Mesa, RADV and Zink. This stack has **not yet been built, linked, or verified on PS4**.

## Repository Structure

| Directory | Description |
|---|---|
| `runner/` | Native Java 25 runner and smoke test |
| `diagnostics/` | JVM, class-loading and LWJGL diagnostics |
| `graphics/orbis-egl/` | Experimental Piglet / EGL / GLES2 foundation |
| `graphics/orbis-zink/` | Preliminary Zink backend and graphics research |
| `patches/` | OpenJDK Orbis port patches |
| `versions/` | Supported JDK source versions |
| `common/` | Shared build components |
| `tools/` | Build and source preparation utilities |
| `docs/` | Technical documentation, status reports and research |
| `.github/workflows/` | CI and build workflows |

## Technical Challenges

Several major components still need to be implemented or verified:

- **Graphics:** A working desktop OpenGL compatibility context is required. GLES2 alone is not sufficient.
- **Windowing and input:** GLFW needs an Orbis-compatible implementation or integration.
- **Native libraries:** The game's Linux `.so` files cannot be loaded directly on Orbis.
- **Audio and video:** FMOD, Bink and related integrations need individual investigation.
- **Physics and other dependencies:** Libraries such as Bullet and Assimp need compatible implementations or replacements.
- **Memory:** The available PS4 application memory and a safe Java heap configuration need to be measured.

For the detailed technical findings and blockers, see the [Project Zomboid Compatibility Report](docs/PROJECT_ZOMBOID_COMPATIBILITY.md).

## Build & Development

Development is currently focused on Linux x86-64 with the OpenOrbis PS4 Toolchain.

Start with:

1. [Build Guide](docs/BUILD_GUIDE.md) — verified runner and diagnostic build instructions.
2. [Project Status & Handoff](docs/PROJECT_STATUS_AND_HANDOFF.md) — technical evidence, source pins and current stopping point.
3. [Next Steps](docs/NEXT_STEPS.md) — continuation plan.
4. [Graphics Feasibility Research](docs/research/PZ_OPENGL_MESA_ZINK_FEASIBILITY.md) — OpenGL, Mesa and Zink investigation.

The existing Java runtime is separate from the normal runner and graphics builds. Do not rebuild or replace it as part of routine development.

## Project Status & Roadmap

The next major milestone is to build the pinned OpenCE/Mesa graphics stack on a suitable hosted runner and obtain an actual PS4 Vulkan/Zink capability report.

If the graphics requirements are met, development can proceed toward:

1. Implementing the Orbis window and graphics integration.
2. Connecting the backend to LWJGL 3.4.1.
3. Testing the earliest Project Zomboid initialization path.
4. Resolving native dependencies one by one.
5. Reaching the first rendered game menu.

A successful first menu frame will be a major milestone. Playable gameplay is a later objective.

## Contributing

Technical investigations, reproducible test results, compatible native libraries, and improvements to the Orbis graphics backend are welcome.

Please keep experimental results clearly separated from verified PS4 results. A successful host build or source compilation does not establish console compatibility.

## License

This project is licensed under **GPL-2.0**.

Third-party components retain their respective licenses and notices. Check the relevant source licenses before redistributing modified code or binaries.

---

<p align="center">
  <strong>Orbisboid</strong>
  <br />
  <sub>Experimenting with Java on PlayStation 4.</sub>
</p>
