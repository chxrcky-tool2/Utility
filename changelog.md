# Changelog
All notable changes to the ChxrCky Macro Bot project will be documented in this file.

## [1.0.7]
### Changed
- **ImGui menu redesign:** the ImGui menu now uses a flat Mega Hack style layout. Accent coloured title bars with a centered title and a "-" button that folds the window, dark grey rows with no gaps, toggles with the accent coloured text and the vertical bar on the right when on, a small corner triangle on rows that have extra options, dark input fields with the label as placeholder, dark sliders showing "Name value" on one line, centered flat buttons and button pairs. The old sections inside the Bot, Global and Player windows are now foldable accent bars. Sub options open inline with a darker background. The Neon accent was adjusted to the new pink. Only the look changed, every option and window is the same as before. The Cocos panel is unchanged.
- Targets Geode 6.1.0 and Geometry Dash 2.2091; CI builds against SDK `v6.1.0`.

## [1.0.6]
### Changed
- **Port to Geometry Dash 2.2091 / Geode 6.0.0-alpha.1 (developer alpha).** `mod.json` targets Geode 6.0.0-alpha.1 and GD 2.2091; paths coming from Geode (`getSaveDir`, `getConfigDir`, `getResourcesDir`, `dirs::getGameDir`) are converted from `asp::fs::Path` once in `src/compat_v6.hpp`; `gd::vector` in the trajectory collision hook is now `std::vector`; headers that Geode v6 no longer includes for us are included explicitly; CI builds against SDK `v6.0.0-alpha.1`. Not yet verified in-game.

### Fixed
- **ImGui menu stuck as a title bar (Beta 5):** double-tapping the ImGui window's title bar collapsed it to just the arrow, title and close button, and the window then never came back. The ImGui window can no longer be collapsed (no collapse arrow, no double-tap collapse), is forced expanded every frame, is re-centered every time it opens so it can't end up off-screen, and ImGui no longer reads or writes its own imgui.ini, so no collapsed or off-screen state is carried between launches. The version line in the Settings tab (Cocos and ImGui) now shows the real version.

### Added
- **ImGui touch scrolling (Beta 5):** drag a finger up or down anywhere in the ImGui menu (including on buttons and checkboxes) to scroll it, and in the Load macro list. A mostly horizontal drag still moves sliders as before. The ImGui window now moves only by its title bar, so dragging the body scrolls instead of dragging the window. ImGui only; the Cocos panel is unchanged.
- **Load macro picker (Beta 4):** "Load macro" now opens a list of your saved macros (all theme foldres plus the game's macros folder, newest first) in both the Cocos panel (6 per page, Prev/Next, Cancel) and the ImGui menu. Tapping a macro loads that exact file and closes the list; the macro name box is updated so Save overwirtes the same macro.
- **Sub-frame physics state snapshots (Beta 3):** both players' full physics state (every member of the trajectory / practice-fix list plus dash, holding, last position and X velocity, positions, rotations, and the layer's time warp and leftover step time) is now captured inside a physics step, not only once per step. Three capture points per step: before inputs (Begin), right after inputs reach the game (Input, live clicks and playback injection), and on every half-tick call (Half, numbered per step). Snapshots live in a fixed-size ring (no per-step allocation, capped at 24 MB, paused above 480 TPS, rewritten in place when a step is replayed).
- **Exact back step:** the back step re-simulation now checks the player state against the snapshot of every step it replays (and every half tick) and restores it the moment it drifts, then settles on the target step against its Begin snapshot, so a rewound frame matches the original run bit for bit. Snapshots newer than the target step are dropped.
- **Macro snapshots (CKY6):** while recording, a portable full-state snapshot (no object pointers, no checkpoint / lock / death flags) is stored every N steps (default 120 at 240 TPS, scaled to the macro TPS) and saved in the macro after the frame fixes. During playback the live state is compared with the snapshot of that exact frame and only restored when it differs, so a healthy run is never touched. A layout hash is saved with them: macros made with a different player layout still load, their snapshots are ignored. CKY1-CKY5 macros still load; saves are now CKY6 (zstd-compressed as before).
- **Always on:** sub-frame snapshots are built into the engine with no toggle and no dependence on Back step. Snapshot interval and Snapshot depth sliders are in the ImGui Bot section. New files `src/subframe.cpp` / `src/subframe.hpp`. The log reports the first drifted field name.
- **CKZ5 compressed macros:** saves are CKY5 data squeezed with Zstd level 3 (written via a temp file, then renamed). Loads decompress automatically; old CKY1-CKY5 files still load.
- **Headless physics (above 240 TPS):** each frame's physics is capped by a time budget (default 12 ms) so the frame never freezes; the game runs slightly slower than real time if the device can't keep up. Hitbox trail / frame window capture pause above 480 TPS.
- **Rendering (Beta) tab** in both the Cocos panel and the ImGui menu: codec, filters (ImGui), resolution, FPS and bitrate, Start/Stop. Uses a built-in Android encoder (MediaCodec H.264 / HEVC to MP4, no dependency mod; video only, no audio), capped at 1080p / 30 FPS. Encoded height is rounded up to a multiple of 16 (1080p is saved as 1920x1088 with black bottom rows). The ImGui "Filters" box is gone because the encoder has no filter chain. New **Help** button in the Rendering tab (Cocos panel and ImGui) reads the phone chipset from Android system properties and sets the render width/height (weak chips 480p, mid chips 720p, fast chips 1080p; unknown chips get 720p). It logs the properties it read. Arm it, then restart the level; it records with a fixed timestep (one game update per video frame) until the level ends, you stop it, or you restart. Videos go to the mod config folder under Renders.

## [1.0.5]
### Added
- **HUD opacity setting:** adjusts the in-level HUD panels (10-100%, default 75%) in every theme. Cocos: Display tab, row below "HUD size". ImGui: Display section. It never changes the menus.
- **Themed floating button:** Cat shows a cat face with "Cat" inside instead of "Cky", Molten rocks shows a magma icon. Cyber (and every other theme) keeps the normal button.
- **Matrix HUD:** now a solid black box with a thin green border (its fill follows the HUD opacity).
- **Cat theme animations (.meow):** near-white pink look with peach pink accents. Click/tap anywhere in the menu spawns a small paw print that floats up and fades (max 8 alive, clipped to the menu, so it never renders outside). 13 static background paws at 0.4 opacity in different sizes (drawn once in Cocos). Springy button bounce, cat-ear toggle box that pops a paw in. Works in both the Cocos panel and the ImGui menu.
- **Molten rocks theme (.lava):** sharp chamfered (hexagonal) corners on windows, buttons and toggle boxes, glowing orange heated-metal gradient border, and tiny rising embers from the bottom of the window (max 16 alive, 30 Hz in Cocos). Cocos toggle is a magma box with an orange check. Works in both the Cocos panel and the ImGui menu.
- **Cky button:** now a true circle (64-sided polygons), 0.5 opacity while idle and 1.0 the instant it is touched.
- **Practice fixes:** the full player state (dash, slope, buffered jump, collision, velocity, ...) is saved with every practice checkpoint and every back-step anchor and re-applied after the game loads it, because the game's own checkpoint only restores part of it. Toggle: Bot tab (Cocos) / Bot section (ImGui).
- **Desync log:** the first-desync and sync-check log lines now also show the game's own time-based frame next to our step counter.
- **Hitbox trail:** Leaves the player's outer and inner hitboxes behind at every physics step. Adjustable length and RGB + opacity colors for both boxes, in the Cocos menu (Display tab, gear next to the toggle) and in ImGui. Rewinds with the back step.
- **ImGui User Interface:** Complete UI overhaul with a toggleable ImGui framework alongside the native Cocos UI for zero-lag playback.
- **Theme Engine:** 20 UI themes: Neon, Ocean, Forest, Sunset, Mono, Cat, Vintage, Sky, Lavender, Rose, Cyber, Crimson, Matrix, Gold, Aurora, Toxic, Dracula, Molten rocks, Mint and Arctic. Ocean got a richer aqua-to-deep-blue palette.
- **Theme = macro format:** every theme has its own macro file extension (Neon `.ne`, Ocean `.sea`, Forest `.leaf`, Sunset `.dusk`, Mono `.null`, Cat `.meow`, Vintage `.vinyl`, Sky `.cloud`, Lavender `.lilac`, Rose `.thorn`, Cyber `.tech`, Crimson `.red`, Matrix `.glitch`, Gold `.Au`, Aurora `.earth`, Toxic `.U`, Dracula `.vamp`, Molten rocks `.lava`, Mint `.mint`, Arctic `.ice`). Macros are saved in the mod's config folder (`com.geode.launcher/.../game/geode/config/chxrcky.cky/Theme macros/`), one folder per theme (`Cat`, `Vintage`, `Molten rocks`, ...). Loading takes the most recently saved file across all theme folders, so changing theme never hides a macro.
- **Theme table:** all themes now live in one place, `src/themes.hpp`, shared by the Cocos menu, the ImGui menu and the HUD.
- **Cky Icon:** Added a customizable, draggable bot icon with adjustable sizing.
- **License Info:** Added GPL-3.0 license information directly to the settings menu.
- **Show trajectory:** My actual best update. Draws the future path. Has a slider for the trajectory to become longer.
- **Frame fix velocity:** Frame fixes now restore vertical velocity (both players), not just position and rotation. (untested)
- **Frame fix interval:** New setting to record a fix every N steps (counted in 240-TPS steps). A fix is also always recorded on every input frame. (untested)
- **Fix order:** Fixes are applied before the step's inputs during playback, matching when they were recorded. (untested)
- **CKY4 format:** Introduced the CKY4 format (CKY3 plus velocity). CKY1-CKY3 macros still load (CKY3 fixes skip the velocity part). (untested)
- **Hitbox fallback + diagnostic log:** Added an extra draw call for hitboxes and a `[cky] hitbox diag:` log line. (untested)
- **Custom TPS Slider:** Added a TPS slider ranging from 1 to 6000. (Note: Real-time performance depends on the device; high TPS may cause extreme lag on mobile).
- **HUD Displayer Settings:** Tweaked and improved the on-screen HUD settings for better customizability and display accuracy.

### Removed
- **Removed the .cky format.** The macro format is now chosen by the theme (Settings of the mod). Old `.cky` files in `game/macros` still load.

### Fixed
- **Menus are fully opaque again:** the Cocos panel and the ImGui menu are solid (1.0 opacity) in every theme, Cat, Cyber, Matrix and Molten rocks included, so they no longer blend into the level or let the main-menu buttons show through the text. Only the in-level HUD can be see-through.
- **Readable text in the decorated themes:** Molten rocks text is pure white / bright yellow, Matrix boxes and toggles are solid black behind the green text, the Cyber laser is drawn behind the text and its grid is dimmer, Cat text is a darker rose, and bright hover / selected fills no longer swallow light labels.
- **HUD panels fade correctly:** the HUD drew translucent shapes with the wrong blend colours (light panels washed out to white). Fixed.
- **Back step:** it now works right after pausing. While playing, a few light "anchor" snapshots are kept per second (no TPS lag), so Back jumps to the last one; after that, stepping forward makes exact one-frame back steps again.
- **TPS slowdown:** The rewind buffer while playing is now off by default (it copied the whole level state every step and capped real TPS), and it is skipped above 240 TPS. 

I don't even know how to make TPS faster

## [1.0.4]
### Added
- **Click Packs:** Integrated custom audio click packs (e.g., Viper 8K) with an adjustable volume slider (up to 200%).
- **Import GDR:** Added a direct importer for `.gdr` files, allowing seamless migration of macros recorded in other bots.
- **Input Offset Slider:** Added a dedicated slider to manually adjust input frame offsets for perfect frame-window alignment.
- **Checkpoint Telemetry:** Added an experimental telemetry toggle for debugging frame desyncs.
- **New CKY3 format:** Added a new format (Not literal named .CKY3, it is just a label.). You now can't transfer the old CKY1 and CKY2 into v1.0.4. For CKY1 (1.0.1) and CKY2 (1.0.2) to work, turn frame fixes off.

## [1.0.3]
### Added
- **Public Release:** First stable build of the ChxrCky Macro Bot.
- **Macro slots:** Added 20 slots of macro saves, so everytime you save, you just gotta slide the slider.

## [1.0.2]
### Added
- **Frame Stepper:** Implemented a basic frame-stepper with backstep functionality.
- **Macro Management:** Added save, load, and clear macro buttons.
- **License Info:** Added GPL-3.0 license to the source code.
- **CKY2 format:** Tho not literal, CKY2 is here because the space that CKY1 takes is 5 Bytes.
- **Noclip:** Allows for the player to pass through solid blocks and spikes without restarting.

## [1.0.1]
### Added
- **Speedhack:** Implemented manual speedhack text input to allow for ultra-precise values (e.g., 0.03x) instead of standard sliders.
- **UI Tweaks:** Basic layout improvements.
- **CKY1 format:** New format for squeezed releases and inputs, taking 5 Bytes per input and release.

## [1.0.0]
### Added
- **Initial Prototype:** Basic framework for recording and playing back player inputs.
- **Geode Integration:** Successfully hooked into the Geometry Dash physics engine.
- **Tested Environment:** Verified working on GD 2.2081 / Geode 5.11.2 (Android).
- **Macro bot:** To record a level, go to practice mode, then after finishing, playback it.
- **CKY format:** 8 Bytes per input (Releases included).
