# Client, Phase 1 blueprint (Minecraft 1.21.11 Fabric, client-only)

Status: architecture only. No implementation code until Royan approves.
Repository root: this folder (`Client`).

---

## 0. Verified facts this blueprint is built on

Nothing below is guessed. Each item was checked against current sources on 2026-11-28.

| Fact | Value | Source |
|---|---|---|
| Minecraft target | 1.21.11 (last obfuscated release) | fabricmc.net/2025/12/05/12111.html |
| Loom plugin id | `net.fabricmc.fabric-loom-remap` (remapping plugin for obfuscated versions, 1.21.11 or older) | docs.fabricmc.net/develop/loom (plugin ids) |
| Loom version | 1.19 (release, not snapshot). 1.14 is the minimum documented for 1.21.11 | github.com/FabricMC/fabric-loom/releases |
| Mappings | `loom.officialMojangMappings()`; Yarn is not maintained past 1.21.11 | docs.fabricmc.net/1.21.11/develop/porting/mappings/loom |
| Loader | 0.20.1 | fabric-example-mod @ 1.21.11 gradle.properties |
| Fabric API | 0.141.6+1.21.11 | same |
| Java | release 21 (`tasks.withType(JavaCompile).options.release = 21`) | fabric-example-mod @ 1.21.11 build.gradle |
| Gradle wrapper | 9.8.2 | fabric-example-mod @ 1.21.11 gradle-wrapper.properties |
| Source sets | `splitEnvironmentSourceSets()`; `src/main` + `src/client` | example mod build.gradle, docs |
| GUI submission | 1.21.8+ GUI/HUD is prepare then draw. `GuiGraphics` methods only add to `GuiRenderState`; `GuiRenderer.prepare()/draw()` consume it | docs.fabricmc.net/1.21.11/develop/rendering/basic-concepts |
| Custom element hook | `GuiGraphics.guiRenderState.submitGuiElement(GuiElementRenderState)` (field is public) | Fabric testmod `GuiRendererNonQuadsTest` @ 1.21.11 |
| Element contract | `buildVertices(VertexConsumer)`, `pipeline()`, `textureSetup()`, `bounds()`, `scissorArea()` | same testmod, `GuiElementRenderState` |
| Pipeline registration | `RenderPipelines.register(RenderPipeline.builder(snippet)...build())` | docs.fabricmc.net/1.21.11/develop/rendering/world |
| Shader references | `RenderPipeline.Builder.withVertexShader("core/gui")` / `withFragmentShader(...)`, `.withSampler("Sampler0")`, `.withUniform(name, type)`, `.withVertexFormat(format, mode)` | Minecraft 1.21.11 `RenderPipeline`, `RenderPipelines` |
| GUI snippet | `GUI_SNIPPET` = `core/gui` shaders + `BlendFunction.TRANSLUCENT` + `POSITION_COLOR`/QUADS + `NO_DEPTH_TEST`, built on `MATRICES_PROJECTION_SNIPPET` | `RenderPipelines.java` @ 1.21.11 |
| Vanilla blur | `GuiRenderState.blurBeforeThisStratum()`, strata split by `TraverseRange.BEFORE_BLUR` / `AFTER_BLUR` | `GuiRenderState.java` @ 1.21.11 |
| HUD hook | `HudElementRegistry.addLast/addFirst(Identifier, HudElement)`, `HudElement` = `(GuiGraphics, DeltaTracker)` | fabric-api @ 1.21.11, docs/rendering/hud |
| World hook | `WorldRenderEvents.*`, extraction vs drawing phases, drawing events support "OpenGL calls" through the engine | fabric-api @ 1.21.11 |
| GUI draw class | `GuiGraphics` (Mojang mappings, 1.21.6-1.21.11). `GuiGraphicsExtractor` is 26.1+ only | fabric-skills matrix, fabric docs |

### Two consequences that overrule parts of the original prompt

1. Raw-GL overlay pass is not viable for the ClickGUI on 1.21.11.
   GUI and HUD are submitted into `GuiRenderState` and drawn later by `GuiRenderer`. Immediate `glDraw*` calls during submission execute before the GUI draw, get sorted behind GUI layers, and are wiped or blurred by the engine's blur stratum. The renderer therefore submits `GuiElementRenderState` objects with a project-owned `RenderPipeline` and custom vertex format. The engine performs the draw. This also removes the need for manual `glGet*` state snapshot/restore: state lives in the pipeline descriptor (blend, depth, cull, write masks), and the engine restores its own state between pipelines. Section 10 of the spec is satisfied by construction, with the safer mechanism.
2. Shaders are `RenderPipeline` descriptors plus shader program resources, not runtime GLSL compilation through `glCreateShader`.
   `withVertexShader(Identifier)` / `withFragmentShader(Identifier)` point at shader programs shipped under `assets/client/shaders/...`. Exact resource layout (JSON definition + `.vsh`/`.fsh` sources) is confirmed against the vanilla jar in wave 0 before writing the SDF shader; the mechanism is fixed, only the file layout detail needs a 2-minute check.

---

## 1. Build and environment

### 1.1 Files

```
build.gradle
settings.gradle
gradle.properties
gradle/wrapper/gradle-wrapper.properties
gradle/wrapper/gradle-wrapper.jar
gradlew  gradlew.bat
.gitignore  .editorconfig  .gitattributes
LICENSE  README.md  CHANGELOG.md  DESIGN.md
```

### 1.2 `gradle.properties` (values, not prose)

```
org.gradle.jvmargs=-Xmx2G
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configuration-cache=true

minecraft_version=1.21.11
loader_version=0.20.1
loom_version=1.19
fabric_api_version=0.141.6+1.21.11

mod_version=0.1.0
maven_group=dev.kestrel
archives_base_name=client
```

### 1.3 `build.gradle`

- `plugins { id 'net.fabricmc.fabric-loom-remap' version "${loom_version}"; id 'maven-publish' }`
- `loom { splitEnvironmentSourceSets(); mods { "client" { sourceSet sourceSets.main; sourceSet sourceSets.client } } }`
- deps: `minecraft "com.mojang:minecraft:${minecraft_version}"`, `mappings loom.officialMojangMappings()`, `modImplementation "net.fabricmc:fabric-loader:${loader_version}"`, `modImplementation "net.fabricmc.fabric-api:fabric-api:${fabric_api_version}"`, `testImplementation platform('org.junit:junit-bom:5.11.4')` + `junit-jupiter`.
- `java { toolchain { languageVersion = JavaLanguageVersion.of(21) }; withSourcesJar() }` and `options.release = 21` on every `JavaCompile`.
- `processResources` expands `version`, `loader_version`, `minecraft_version`, `java_version` in `fabric.mod.json`.
- `test { useJUnitPlatform() }`. Unit tests must load without Minecraft on the classpath, so pure logic (settings, config, math, layout, packing) stays free of `net.minecraft.*` imports. Anything touching MC gets a headless harness check instead.
- No shadowJar, no jar-in-jar: zero runtime dependencies beyond Fabric API. JSON via Gson already on the Minecraft classpath (`com.google.gson`).

### 1.4 Run and install flow

- `./gradlew runClient` boots a dev client. Loom generates the IntelliJ run config `Minecraft Client`; no manual VM args.
- `./gradlew build` produces `build/libs/client-0.1.0.jar` (remapped, the file that ships), `-sources.jar`, and the unremapped dev jar. Ship only the plain jar.
- Install: drop `client-0.1.0.jar` in `.minecraft/mods` next to Fabric Loader 0.20.1 and Fabric API 0.141.6+1.21.11. No injector, no launcher, no service.
- IntelliJ: import as Gradle project, JDK 21, enable annotation processing off (Mixin AP is configured by Loom), run `Minecraft Client`.
- CI/local check chain for this repo: `./gradlew build` (compiles both source sets, runs the Mixin AP and unit tests) then, on a machine with a display, `./gradlew runClient` plus the harness task. This cloud VM has no display or GPU, so `runClient` and pixel capture cannot run here; that limitation is reported, never papered over.

---

## 2. Repository tree

`<k>` = `dev.kestrel.client`, `<kc>` = `dev.kestrel.client.client`.

```
src/main/java/<k>/ClientMod.java
src/main/resources/fabric.mod.json
src/main/resources/assets/client/icon.png

src/client/java/<kc>/ClientModClient.java
src/client/java/<kc>/core/
src/client/java/<kc>/event/
src/client/java/<kc>/module/
src/client/java/<kc>/setting/
src/client/java/<kc>/config/
src/client/java/<kc>/render/
src/client/java/<kc>/render/backend/
src/client/java/<kc>/ui/
src/client/java/<kc>/ui/animation/
src/client/java/<kc>/ui/theme/
src/client/java/<kc>/ui/widget/
src/client/java/<kc>/ui/screen/
src/client/java/<kc>/input/
src/client/java/<kc>/notification/
src/client/java/<kc>/hud/
src/client/java/<kc>/mixin/
src/client/java/<kc>/util/
src/client/java/<kc>/debug/
src/client/java/<kc>/mapping/
src/client/resources/client.mixins.json
src/client/resources/assets/client/shaders/core/sdf.json  sdf.vsh  sdf.fsh
src/client/resources/assets/client/font/instrument-sans-*.png + metrics.json
src/client/resources/assets/client/icons/atlas.png + icons.json
src/client/resources/assets/client/lang/en_us.json

src/test/java/<k>/... (pure JVM tests)
tools/atlas_gen/            offline SDF atlas generator + sources
tools/screenshot_harness/   capture driver and image comparison
knowledgebase/*.md
DESIGN.md
```

The `main` source set holds only the mod id, logger and icon. All logic is client-only, which is why `fabric.mod.json` declares `"environment": "client"` and one `client` entrypoint.

---

## 3. File-by-file breakdown

### 3.1 Bootstrap and core

| File | Responsibility | Reuse |
|---|---|---|
| `ClientMod.java` | Holds `MOD_ID`, `LOGGER` (SLF4J), `id(String)`; no game logic. | Every class references one id/logger source; the mod stays client-only without a common bootstrap. |
| `ClientModClient.java` | Single ordered bootstrap: services, config load, renderer pipeline registration, HUD, input, keybinds, GUI screen factory, shutdown hook. Wraps each stage in a try/catch that logs and disables only the failed subsystem. | The only place that knows initialization order; every subsystem is constructed and injected, never looked up statically. |
| `core/ModContext.java` | Immutable holder of the initialized services (config, modules, renderer, notifier, keybinds, hud). | Replaces global singletons; tests construct a context with fakes. |
| `core/ClientThread.java` | Guards `mc.execute(...)`, `assertClientThread()`, and a `TickQueue` drained once per client tick. | One place defines thread rules; no MC object is touched from a worker. |
| `core/FrameClock.java` | Monotonic nanos, clamped per-frame delta (cap 100 ms), frame counter, `nowMillis()`. | Animations consume one deterministic clock, so behavior is testable and independent of FPS. |
| `core/Services.java` | Lazy accessor for the active `ModContext` with a clear failure if bootstrap did not run. | Keeps constructors explicit while allowing event entrypoints to reach context without statics per class. |
| `core/Shutdown.java` | Closes GPU buffers, saves config, flushes logs on client stop. | One idempotent cleanup path used by the Fabric lifecycle callback. |

### 3.2 Events

| File | Responsibility | Reuse |
|---|---|---|
| `event/EventBus.java` | Typed registration with priorities and a stable order; dispatch iterates a pre-sized array, no streams, no per-frame allocation. | Every subsystem subscribes; nothing polls the game in a loop. |
| `event/Event.java` | Marker interface with `cancelable()` default false. | Uniform dispatch contract. |
| `event/events/ClientTickEvent.java` | Pre/post tick phases with the tick counter. | Modules that must mutate player state use post tick on the client thread. |
| `event/events/FrameEvent.java` | Frame start (after delta known) and frame end (after GUI draw submission) with `deltaSeconds`. | Single animation/layout timing source. |
| `event/events/HudSubmitEvent.java` | Carries `GuiGraphics` + `DeltaTracker` during HUD submission. | HUD and notifications share one submission path. |
| `event/events/ScreenEvent.java` | Opened/closed/init with the `Screen` instance. | Modules react to screens without mixins. |
| `event/events/InputEvent.java` | Key press/release/repeat, mouse button, scroll, with a consumed flag. | Keybinds and GUI share one input truth, no duplicate GLFW callbacks. |
| `event/events/WorldEvent.java` | Join, leave, dimension change. | Per-world module state resets and HUD gating. |
| `event/events/ConfigEvent.java` | Loaded, saved, migrated. | UI and modules can refresh cached state. |
| `event/FabricBridge.java` | The only class that touches Fabric callbacks (`ClientTickEvents`, `ClientLifecycleEvents`, `ScreenEvents`, `HudElementRegistry`). | Event API stays testable; swapping a Fabric callback for a mixin never leaks upward. |

Input has no stable Fabric callback for raw key/mouse state, so exactly two mixins feed `InputEvent`: `KeyboardMixin` and `MouseMixin`.

### 3.3 Modules

| File | Responsibility | Reuse |
|---|---|---|
| `module/Module.java` | Abstract base: id, display name, description, category, enabled state, keybind, settings root, `onEnable/onDisable/onTick/onFrame/onHud`, no UI or renderer types. | Independent testability; the GUI reads metadata only. |
| `module/ModuleRegistry.java` | Ordered registration, duplicate-id rejection, category grouping derived from registered modules only, cached arrays for rendering. | Categories cannot drift from reality; the GUI never invents counts. |
| `module/ModuleCategory.java` | Enum with id, label, order. Only categories with at least one module are exposed by the registry. | No empty Combat/Mace/Spear sections in the first jar. |
| `module/ModuleMetadata.java` | Immutable record (id, name, description, category, default keybind) detached from the live module. | Search, config and layout operate on plain data. |
| `module/ModuleState.java` | Persisted per-module state: enabled, keybind, settings values. | Config serializes state, never live objects. |
| `module/modules/movement/SprintModule.java` | Holds the sprint key while enabled using standard input APIs. | Proves the module pipeline end to end. |
| `module/modules/visual/FullbrightModule.java` | Gamma override with save/restore of the original value on disable. | Demonstrates settings + state restoration. |
| `module/modules/visual/ZoomModule.java` | Hold-to-zoom FOV multiplier with smooth in/out. | Demonstrates keybind-held lifecycle, not just toggles. |
| `module/modules/visual/NoHurtCamModule.java` | Suppresses hurt camera tilt via a narrowly scoped redirect mixin registered from the module. | Demonstrates module-scoped mixin gating. |
| `module/modules/player/CoordinatesCopyModule.java` | Copies formatted coordinates to the clipboard on keybind. | Demonstrates action modules with no per-tick cost. |

### 3.4 Settings

| File | Responsibility | Reuse |
|---|---|---|
| `setting/Setting.java` | Base: stable id, label, description, default supplier, `isModified()`, `reset()`, `accept(SettingVisitor)`. | One contract for serialization, UI and reset. |
| `setting/BooleanSetting.java` | Toggle with default. | Shared by all toggles. |
| `setting/NumberSetting.java` | Double with min/max/step/unit, clamped validation, formatter. | Sliders and numeric fields read bounds from the setting. |
| `setting/EnumSetting.java` | Typed enum cycling with display labels. | No string-typed mode settings. |
| `setting/ColorSetting.java` | ARGB color with alpha, hex codec. | Theme accent and per-module colors. |
| `setting/KeybindSetting.java` | GLFW key or mouse binding, modifier awareness, conflict detection with other keybinds. | One resolution path for modules and GUI. |
| `setting/StringSetting.java` | Text with max length and validation predicate. | Search persistence and future text modules. |
| `setting/SettingGroup.java` | Named, ordered group; supports nested groups and visibility predicate. | Settings panels render groups without special cases. |
| `setting/SettingVisitor.java` | Visitor so config and UI read settings without instanceof chains. | Adding a setting type touches one codec and one widget. |

### 3.5 Config

| File | Responsibility | Reuse |
|---|---|---|
| `config/ConfigManager.java` | Owns profiles, debounced dirty-flag saves (client tick, never in render), atomic write via temp file + move, failure rollback to last good profile. | All persistence in one place. |
| `config/ConfigProfile.java` | In-memory model: schema version, module states, GUI window state, theme overrides, HUD layout. | Serializes plain data; no live object graphs. |
| `config/ConfigSerializer.java` | Explicit Gson adapters per setting type; deterministic key order; unknown keys preserved on round-trip. | Forward compatibility without magic reflection. |
| `config/ConfigMigration.java` | Versioned migration chain with a `Migration` per schema bump; failure writes `config-backup-<ts>.json` before refusing. | Schema changes never destroy user data. |
| `config/JsonStore.java` | Read/write helper: temp file, fsync, atomic move, size cap, clear exceptions. | Reused by theme, HUD layout and screenshot scenarios. |
| `config/StateCodec.java` | Applied per-module state mapping by stable id, tolerant of removed modules and unknown settings. | Removing a module cannot break a config. |

### 3.6 Renderer (the core custom system)

| File | Responsibility | Reuse |
|---|---|---|
| `render/Renderer2D.java` | Public immediate-style API called during the submission phase: `rect, outline, shadow, glow, ring, line, image, text, icon, pushClip, popClip`, plus `begin/end`. Fronts a `PrimitiveBuffer`. | Only API the UI and HUD use; they never see pipelines or buffers. |
| `render/backend/SdfPipeline.java` | Registers the project `RenderPipeline` once (SDF shaders, custom vertex format, translucent blend, no depth, 3 samplers). | One pipeline means one draw call per clip region; no per-frame pipeline creation. |
| `render/backend/SdfVertexFormat.java` | Custom `VertexFormat`: Position (f32x3), Color (u8x4 normalized), UV (f32x2), Rect (f32x4), Style (f32x4). | Per-primitive SDF data travels in the vertex stream, because `GuiRenderer` binds no custom uniforms for elements. |
| `render/backend/SdfElement.java` | `GuiElementRenderState`: holds the packed vertex block, pipeline, texture setup, scissor rect and computed bounds; `buildVertices` writes the block. | The only bridge between our buffer and the engine. |
| `render/backend/PrimitiveBuffer.java` | Growable float array arena with a quad writer, per-clip segment list, primitive counters; reset per frame, never reallocated after warmup. | Zero per-primitive objects, zero per-frame collections. |
| `render/backend/Quad.java` | Static packing helpers: corner order, rect/style layout, SDF sign convention, radius clamping. | Keeps packing math testable in plain JUnit. |
| `render/backend/ScissorStack.java` | Top-down clip stack in GUI-scaled coordinates, intersection with parent, emits a new segment when the clip changes; converts to `ScreenRectangle`. | Correct clipping is structural, not shader-side guessing. |
| `render/backend/AtlasTexture.java` | Loads an R8/SDF PNG into a `GpuTexture`, sets clamp/linear filtering, closes on shutdown. | Font and icon atlases share one uploader. |
| `render/backend/TextureSetupFactory.java` | Builds `TextureSetup` with font atlas (Sampler0), icon atlas (Sampler1) and optional backdrop (Sampler2). | One draw can cover fill, text, icon and image. |
| `render/backend/Backdrop.java` | Optional restrained backdrop: calls `guiRenderState.blurBeforeThisStratum()` on the panel stratum, then tints. Off by default on low-end hardware. | Vanilla blur cost and correctness instead of a second custom blur pass. |
| `render/backend/DrawStats.java` | Per-frame element count, quad count, submitted vertex bytes, submission microseconds. | Consumed by the debug overlay and harness assertions. |
| `render/TextRenderer.java` | SDF text: em-based sizing, cap-line baseline math, `measure`, `lineHeight`, `elide`, UTF-8 decode with replacement, kerning off by default. | One text path for GUI, HUD and notifications. |
| `render/FontMetrics.java` | Loaded from the generated `metrics.json`: units per em, ascent, descent, cap height, per-codepoint advance and atlas UVs. | No runtime font parsing, no native stb dependency. |
| `render/IconSet.java` | Glyph lookup by semantic name, UV and optical size from `icons.json`. | Semantic names, not decorative glyph picking. |
| `render/Easing.java` | `outCubic`, `outQuint`, restrained `outBack`, `lerp`, `clamp01`. | Pure math, unit tested. |
| `render/RenderMath.java` | GUI-scaled to framebuffer conversion, rounding policy, alpha premultiplication checks. | One conversion rule, no per-widget math. |

### 3.7 UI

| File | Responsibility | Reuse |
|---|---|---|
| `ui/UiContext.java` | Per-frame state: mouse position, click/hold/release edges, scroll, keyboard focus, GUI scale, delta seconds, safe-area rect. | Widgets stay stateless functions of context plus their own animation state. |
| `ui/UiInput.java` | Hit testing, hover/active/focus identity, drag capture, scroll consumption. | One interaction model for every widget. |
| `ui/Layout.java` | Rect record math: inset, split, stack, scroll viewport, clamp. | Pure functions, unit tested, no magic numbers. |
| `ui/UiNode.java` | Lightweight per-frame descriptor: id, rect, role, state, animation handles. | Layout is rebuilt each frame while animation state persists by id. |
| `ui/screen/ClickGuiScreen.java` | `Screen` subclass: owns the window layout, submits exactly the primitive elements for the frame, handles keyboard navigation and Escape close, persists window position/size. | The only UI entrypoint; modules never reference it. |
| `ui/widget/WindowFrame.java` | macOS-style shell: traffic-light controls at left, centered title, drag to move, resize handle, shadow. | Shell drawing isolated from panel content. |
| `ui/widget/Sidebar.java` | Category navigation with accent indicator, keyboard traversal, collapse on narrow widths. | Categories come from `ModuleRegistry`. |
| `ui/widget/ModuleCard.java` | Row card: name, keybind chip, status dot, right-side toggle, expand chevron for settings. | Single card implementation for all modules. |
| `ui/widget/SettingsPanel.java` | Renders the selected module's setting groups with per-type rows, visibility predicates, reset control. | Setting type to widget mapping in one switch. |
| `ui/widget/SettingRow.java` | Row primitives for bool/number/enum/color/keybind/string. | Reused by settings panel only, no duplication. |
| `ui/widget/ScrollView.java` | Virtualized scroll region with clip, inertial offset, scrollbar. | Module list and settings share it. |
| `ui/widget/SearchField.java` | Query input, caret, match filtering by name/id/description, empty-state copy. | Real filtering against the registry, no fake results. |
| `ui/widget/Toggle.java` | Switch with knob animation and focus ring. | Single toggle used everywhere. |
| `ui/widget/Tooltip.java` | Delayed tooltip with wrapping and screen-edge flip. | Descriptions from module/setting metadata. |
| `ui/widget/FocusRing.java` | Keyboard focus outline honoring the theme and contrast. | Accessibility requirement in one place. |
| `ui/widget/NotificationsLayer.java` | Draws the notification host as toasts inside the GUI space. | Shares `Notifier` state with the HUD path. |
| `ui/theme/Theme.java` | Resolved token bundle used by widgets; supports accent override and one alternate surface mode. | Widgets read tokens only. |
| `ui/theme/ThemeTokens.java` | Token record: surfaces, text hierarchy, accent, semantic colors, spacing grid, radii, type scale, motion, shadow, backdrop. | One place to restyle the whole UI. |
| `ui/theme/ColorScale.java` | Neutral ramp generation from a base hue with contrast validation. | Guarantees WCAG AA text contrast in both surface modes. |
| `ui/theme/Typography.java` | Type scale in em, weights, tracking, cap-height alignment helpers. | No ad-hoc font sizes in widgets. |
| `ui/theme/MotionTokens.java` | Named durations: hover 140 ms, open 240 ms, toggle 160 ms, toast in 180 ms, out 220 ms. | Motion values live beside the theme, not in components. |
| `ui/theme/ThemeStore.java` | Persists accent and surface mode through `JsonStore`. | Theme survives restarts. |
| `ui/animation/Anim.java` | One animated double: target, current, velocity, `update(dt)`, `settled()`, `snap()`. | Every animated value is this class. |
| `ui/animation/AnimCurve.java` | Critically damped spring and fixed-duration easing strategies with identical API. | Swap strategy per value without touching widgets. |
| `ui/animation/AnimRegistry.java` | Keyed `Anim` map with id-based lookup and frame-end sweep of unused ids. | Persistent motion across rebuilt layout. |
| `ui/animation/Progress.java` | 0..1 lifetime progress for toasts and transient highlights. | Reused by notifications and the status dot. |
| `ui/UiIds.java` | Stable string ids for window, panels, rows, toggles derived from module/setting ids. | Stable animation identity and focus memory. |

### 3.8 Input, notifications, HUD

| File | Responsibility | Reuse |
|---|---|---|
| `input/KeybindManager.java` | Binds keybinds from settings to `InputEvent`, handles press/hold/repeat, conflict warnings, unbind. | One resolution path for modules. |
| `input/KeyNames.java` | GLFW scancode to label mapping, canonical formatting. | GUI chips and config use the same names. |
| `input/CursorLock.java` | Releases and re-locks the cursor around GUI open/close, restores previous grab state. | Prevents the classic "mouse grabbed after GUI" bug. |
| `notification/Notifier.java` | Queue with lifetime, dedupe by key, max visible count. | Modules report state changes without drawing. |
| `notification/Notification.java` | Immutable toast data: key, title, body, level, created time. | Drawn by GUI or HUD renderer. |
| `hud/HudManager.java` | Registers one `HudElementRegistry` element, gates on F3/debug/hideGui, dispatches to enabled elements, edits via drag. | One HUD hook for all elements. |
| `hud/HudElementBase.java` | Abstract HUD widget: position, scale, anchor, enabled setting, `render(Renderer2D)`. | Adding an element touches one class. |
| `hud/elements/FpsElement.java` | Frame time and FPS from the frame clock. | Real measured data. |
| `hud/elements/CoordsElement.java` | Position, dimension, facing in scaled coordinates. | Real world state. |
| `hud/elements/KeystrokesElement.java` | WASD, space, shift, mouse buttons with pressed state from `InputEvent`. | Same input truth as keybinds. |
| `hud/HudEditorScreen.java` | Drag-to-place mode with grid snapping and reset. | Writes through the same config profile. |

### 3.9 Mixins (all client-side, all narrow)

| File | Target and reason |
|---|---|
| `mixin/KeyboardMixin.java` | `Keyboard.onKey` / `Keyboard.onChar`: Fabric has no client key callback, and the ClickGUI and keybinds need raw press/release/repeat with consume semantics. Injects at head of the vanilla method, calls `InputEvent`, cancels when consumed. |
| `mixin/MouseMixin.java` | `Mouse.onMouseButton` and `Mouse.onMouseScroll`: same reason for mouse edges and scroll; consumed events stop vanilla handling while the GUI is open. |
| `mixin/GameRendererMixin.java` | `GameRenderer.render` hurt-camera path: `@Redirect` on the hurt tilt calculation, gated by `NoHurtCamModule` through a static boolean check. Registered only because no Fabric event covers it. |
| `mixin/MinecraftClientMixin.java` | `MinecraftClient.setScreen`: emits `ScreenEvent` before/after so the cursor and input capture restore correctly, which `ScreenEvents` cannot order against. |

`client.mixins.json`: `"required": true, "minVersion": "0.8", "package": "dev.kestrel.client.client.mixin", "compatibilityLevel": "JAVA_21", "client": [...]`, no `mixins` (common) section. Every target signature is verified against 1.21.11 Mojang mappings in the dev environment before commit; no obfuscated names anywhere.

### 3.10 Utilities, mapping, debug

| File | Responsibility |
|---|---|
| `util/MathUtil.java` | `clamp`, `lerp`, `smoothstep`, `approach`, rect intersection. Pure. |
| `util/ColorUtil.java` | ARGB packing, alpha multiply, contrast ratio (WCAG), hex parse/format. Pure, unit tested. |
| `util/StringUtil.java` | Elision with measured widths, truncation, safe null handling. |
| `util/Utf8.java` | Codepoint iteration with replacement for invalid sequences. Pure, unit tested. |
| `util/ResourceUtil.java` | Resource lookup by `Identifier`, clear failure with the missing path in the message. |
| `mapping/MappingGuard.java` | Fails fast with an actionable message if a runtime lookup namespace does not match the Loom namespace, instead of silently returning wrong names. |
| `mapping/ReflectionCache.java` | Isolated reflective lookup with cached `MethodHandle`s, used only for optional soft integration; no hardcoded obfuscated names, resolution through the loader's mapping resolver. |
| `debug/PerfRecorder.java` | Ring buffer of last 300 frames: submission time, draw calls, quads, allocated bytes estimate. |
| `debug/DebugOverlay.java` | Opt-in overlay (`F3`-independent toggle) showing real timings and counters, mono face for tabular digits. |
| `debug/HarnessDriver.java` | Dev-only driver behind `-Dclient.harness=1`: fixed GUI scale, fixed seed, scripted scenarios, screenshot capture, deterministic exit. Never active in a production jar. |

### 3.11 Resources

| File | Notes |
|---|---|
| `fabric.mod.json` | `id: client`, `version: ${version}`, `environment: client`, `entrypoints.client: [dev.kestrel.client.client.ClientModClient]`, `depends: fabricloader >=0.20.1, minecraft ~1.21.11, java >=21, fabric-api *`, `mixins: [{config: client.mixins.json, environment: client}]`. No common entrypoint because there is no common code. |
| `assets/client/shaders/core/sdf.json` + `sdf.vsh` + `sdf.fsh` | The single SDF shader program: analytic rounded-rect/SDF evaluation, fwidth coverage, mode switch, three samplers. |
| `assets/client/font/*.png` + `metrics.json` | Generated offline by `tools/atlas_gen`, R8 distance field, fixed codepoint set, em metrics. |
| `assets/client/icons/atlas.png` + `icons.json` | Generated offline from the in-repo SVG set, R8 SDF, semantic names. |
| `assets/client/lang/en_us.json` | Display names and descriptions for modules and categories, so copy lives in one file. |

---

## 4. Fabric integration map

- Entrypoint: exactly one `ClientModInitializer`. It runs before the first tick, so pipeline registration and texture upload are safe there; nothing touches a world.
- Events: `ClientTickEvents.END_CLIENT_TICK` feeds `ClientTickEvent`; `ClientLifecycleEvents.CLIENT_STOPPING` feeds `Shutdown`; `ScreenEvents.AFTER_INIT`/`BEFORE_REMOVE` feed `ScreenEvent`; `HudElementRegistry.addLast` feeds `HudSubmitEvent`.
- Rendering: no render mixin for GUI or HUD. The GUI screen's `render(GuiGraphics, ...)` and the HUD element callback both run in the submission phase; they build primitives and call `guiRenderState.submitGuiElement(...)` once per clip segment. `GuiRenderer` draws them with our pipeline.
- World rendering (if a module later needs it): `WorldRenderEvents` extraction for data, drawing event for submission through the engine, never raw `glDraw*`.
- Resource loading: `Identifier` based, loaded on first use with `Minecraft.getInstance().getResourceManager()`, gated to the client thread, with a clear failure message naming the missing asset.
- Input: the two mixins above, because Fabric API has no raw key/mouse callback; everything downstream consumes `InputEvent`.
- Client thread rules: all MC access on the client thread. GuiRenderer may prepare on another thread; therefore our primitives are immutable packed floats copied into the element, and nothing in a submitted element reads live game state during draw.
- Backdrop: the vanilla blur stratum, opted into per GUI open, not a custom post chain.

---

## 5. Renderer architecture

### 5.1 Batching and draw calls

- One `RenderPipeline`, one custom `VertexFormat`, one element per clip region.
- Primitives are appended as 4 vertices each; a quad carries position, color, uv, rect and style.
- Target: 1 draw call for a normal ClickGUI frame, 2 to 4 when the sidebar, settings panel and search each establish a nested clip. Text and icons do not add draws because the font atlas, icon atlas and backdrop share the same pipeline through `Sampler0/1/2`.
- Draw count is reported by `DrawStats` and asserted by the harness, not promised.

### 5.2 Primitive modes

The shader's mode lives in `Style.z`: `FILL, STROKE, TEXT, ICON, IMAGE, SHADOW, GLOW, RING, SWEEP, LINE, TEXT_BLOOM`. `Rect` holds the primitive bounds in GUI space, `Style.xy` holds radius/spread, `Style.w` holds mode-specific data (stroke width, ring thickness, sweep angle, bloom strength). Angular primitives use angular distance from the rect center; shadows and glows use exponential attenuation; all edges use `fwidth` based analytic coverage, clamped to a maximum of ~1.25 px to keep small type crisp.

### 5.3 Text and icons

- Atlases are generated at build time by `tools/atlas_gen` (offline, deterministic, versioned in git): TrueType to high-resolution coverage, then Euclidean distance transform, then R8 PNG plus metrics JSON.
- No stb_truetype, no FreeType, no native dependency, no runtime font parsing, no atlas rebuild in game.
- Typeface: Instrument Sans (SIL OFL, redistributable) for UI text; JetBrains Mono (OFL) only for numeric readouts in the debug overlay, where tabular digits serve alignment. License texts ship in `LICENSE` and `tools/atlas_gen/fonts/`.
- Icons: a small in-repo SVG set on a 16 px grid, linear, 1.5 px stroke, geometric, semantic only (search, close, chevron, check, keyboard, eye, gauge, pin). No sparkle, star, lightning, orb.
- Favicon-equivalent `icon.png` is the mod icon, drawn to the same grid.

### 5.4 State safety

- No raw GL calls in the renderer path. Blend, depth, cull, write masks and vertex layout are declared on the pipeline; the engine binds and restores them around our draw.
- The only engine state we touch is `guiRenderState.submitGuiElement`, `submitGuiElement` ordering (via strata) and `blurBeforeThisStratum` once per frame.
- GPU objects we own: two atlas textures, closed on shutdown. No per-frame allocation of GPU objects, no framebuffer of our own.
- Clipping uses the element's `scissorArea`, so correctness does not depend on shader branching.

### 5.5 Threading

Submission happens on the client thread. The packed buffer is plain floats and can be copied to another thread safely; nothing else crosses. Worker use is limited to config serialization and atlas-independent math.

---

## 6. ClickGUI and animation

### 6.1 Design Read (antislop, DURING mode)

Reading this as: in-game client utility ClickGUI for competitive players running private-server tests, in a macOS desktop utility language, dial ENERGY 1 / RHYTHM 2 / MOTION 1.

One-line reasons:
- Color: near-neutral graphite surfaces with a single configurable accent, because the mod overlays live gameplay and must not compete with it.
- Type: Instrument Sans at three sizes with a clear cap-height grid, because a dense list of names needs calm, readable hierarchy, not personality per row.
- Layout: fixed left rail plus a single scrolling content column, because a desktop utility window reads left to right and the player's task is find, toggle, tune.
- Spacing: 4 px token grid with generous row height, because rows are clicked mid-game and need forgiving targets.
- Cards: rows, not floating cards, because elevation on every element would flatten hierarchy and contradict the single-window shell.
- Icons: one geometric family on a 16 px grid, used only where a word is too slow (search, chevron, close, keybind).
- Motion: hover and open transitions only, 140 to 240 ms, because animation must explain state change, not decorate the window.
- Hierarchy: one focal point per screen (the active module list), sidebar and header defer by contrast and weight.

No gradients as a default, no glass on more than the window surface, no shadow on rows, no pill-shaped inputs, no pill badge labels, no em dashes in any copy. Percentages, counts and status text in the UI come from live registry or runtime state only.

### 6.2 Structure

- Window: 720x480 default at GUI scale 2, min 520x360, draggable by header, resize at the bottom-right corner, position and size persisted per profile.
- Header: three traffic-light controls at left (close, minimize-to-HUD, settings), centered title `Client`, right side shows a keybind hint and a search affordance.
- Left rail: categories from the registry with a 2 px accent indicator on the active row; count of enabled modules per category is real.
- Content: search field, module rows grouped by category, each row with name, description line on hover, keybind chip, state dot and toggle; expanding a row reveals settings inline.
- Empty states: no matches shows the query and a clear action, no modules in a category never occurs because categories derive from modules.
- Keyboard: Tab traversal with a visible focus ring, arrows within lists, Enter toggles, Escape closes, `/` focuses search.
- Notifications: toasts in the top-right of the window, max three, auto-dismiss with a 180/220 ms in/out.

### 6.3 Animation

- `Anim` per value, keyed by `UiIds`. Hover 140 ms, expand 240 ms, toggle 160 ms, window open 220 ms with 8 px slide, toast lifetime progress.
- Critically damped spring only for the toggle knob and scroll inertia; eased cubic for opacity and size; no bounce anywhere else.
- Delta-time from `FrameClock`, clamped, so 30 fps and 240 fps produce the same durations.

### 6.4 Theme tokens

`ThemeTokens` holds: surface-0/1/2, line, text-primary/secondary/tertiary, accent (+hover/pressed/soft), success/warn/danger, spacing scale (2/4/8/12/16/24/32), radii (4/6/10/14), type scale (11/12/13/16), motion durations, shadow spread/opacity, backdrop blur toggle. Contrast is validated at load: primary text at least 4.5:1 on both surface-0 and surface-1, or the theme fails loudly with the failing pair.

### 6.5 Scaling

Layout is in GUI-scaled coordinates from `GuiGraphics`/window. Pixel conversion happens once in `RenderMath` for SDF edge widths. The window clamps to the safe area at every scale, and the harness checks 1x, 2x, 3x, and odd aspect ratios.

---

## 7. Performance plan

- Budget: overlay submission (CPU) target under 0.5 ms with the GUI open on a representative low-end machine, and draw calls at 1 to 4. This is measured, never promised: `DrawStats` records submission nanos, and the debug overlay plus harness print p50/p95 over 300 frames.
- Allocations: quads packed into a growable float arena; no per-primitive objects, no streams, no lambda pipelines, no string concatenation in render code; labels resolved once into the element block.
- Caching: registry arrays, category lists, settings flattening and font glyph metrics computed at load or on change, invalidated by `ConfigEvent`.
- No work when closed: the HUD element returns immediately if nothing is enabled and the GUI is closed; no blur requested; no buffer touched.
- Submission cost scales with primitive count only; the draw cost is the engine's.
- Instrumentation: `PerfRecorder` ring buffer, `DebugOverlay` with submission microseconds, draw calls, quads, and TextureSetup count; harness asserts geometry and ink bounds within tolerance.

---

## 8. Testing and harness

- Pure JUnit (no MC): setting round-trip, config migration and unknown-key preservation, registry duplicate rejection, keybind resolution and conflicts, animation timing at fixed deltas, layout/clip intersection, color contrast and token validation, quad packing invariants, UTF-8 replacement, elide width behavior.
- Screenshot harness (`tools/screenshot_harness`): launches `runClient` with `-Dclient.harness=1`, forces GUI scale, window size, theme and scenario (open GUI, expand module, search miss, notification stack, HUD edit mode), captures PNGs into `tools/screenshot_harness/out/`, then `ImageCompare` measures ink bounds, geometry edges per token, and color-run deltas against references.
- Honest limitation: this cloud VM has no display or GPU, so `runClient`, screenshots and GL behavior cannot be executed here. Compilation, unit tests and static checks run here; visual verification runs on Royan's machine or CI with a display, and I will say so rather than claim it.

---

## 9. Implementation roadmap (waves, each ends in a compile-clean state)

1. W0 bootstrap: build files, wrapper, gitignore, LICENSE, README, fabric.mod.json, icon, `ClientMod`, `ClientModClient` that logs and no-ops, `client.mixins.json` empty. Check: `./gradlew build` green, jar in `build/libs`.
2. W1 core: `EventBus`, `FabricBridge`, `ClientThread`, `FrameClock`, `Module`/`ModuleRegistry`/categories, one real module (`Sprint`), keybind setting, config manager with atomic write. Check: unit tests, client tick log at debug level.
3. W2 renderer substrate: `SdfPipeline`, `SdfVertexFormat`, `PrimitiveBuffer`, `Quad`, `SdfElement`, `Renderer2D.rect/outline`; temporary debug HUD quad. Check: compiles, runs, one draw call in `DrawStats` on a display machine.
4. W3 text and icons: `tools/atlas_gen` (fonts, SDF, metrics, icons), `atlas_gen` output committed, `AtlasTexture`, `TextRenderer`, `IconSet`, `measure/elide` tests.
5. W4 GUI shell: `ClickGuiScreen`, `WindowFrame`, `Sidebar`, `ModuleCard`, `ScrollView`, `UiContext`, `UiIds`, theme tokens and `ThemeStore`; open with a keybind. Check: build plus harness scenario `open`.
6. W5 animation and interaction: `Anim`, `AnimCurve`, `AnimRegistry`, hover/expand/toggle motion, drag and resize, focus ring, keyboard nav, search.
7. W6 settings UI and HUD: `SettingsPanel`, `SettingRow` widgets, `HudManager` with three real elements, `HudEditorScreen`, notifications layer.
8. W7 remaining modules: `Fullbright`, `Zoom`, `NoHurtCam` (+ its gated mixin), `CoordinatesCopy`; keybind manager and conflicts.
9. W8 config completeness: schema version 1, migrations harness, theme and HUD layout persistence, backup-on-failure path, tests.
10. W9 diagnostics and harness: `PerfRecorder`, `DebugOverlay`, `HarnessDriver`, scenarios, reference PNGs, `ImageCompare`.
11. W10 hardening and ship: allocation pass with measurements, draw-call audit, log hygiene, README install steps, CHANGELOG, tag `v0.1.0`; deliver `build/libs/client-0.1.0.jar`.

Each wave: I present the files, they compile, then the next wave. No wave is skipped or summarized.

---

## 10. Knowledge base entries planned

`fabric-lifecycle-and-thread-rules.md`, `gui-render-state-1.21.11.md`, `shader-pipeline-and-vertex-format.md`, `sdf-sign-and-antialiasing.md`, `atlas-generation-pitfalls.md`, `mixin-targeting-notes.md`, `scissor-and-blur-strata.md`, `hot-path-allocation-log.md`, plus the measured overlay timings once the renderer runs on real hardware.
