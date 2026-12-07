# The Enigma Box

Three sequential puzzles and a mechanical core ending in one C++ / OpenGL / FreeGLUT project. Keep editing main.cpp in place.

## Build and launch
Open the TheEnigmaBox folder itself in VS Code.
- Ctrl+Shift+B: TheEnigmaBox: Build Debug x64.
- Ctrl+Shift+P > Tasks: Run Task > TheEnigmaBox: Run Debug x64.
- Or choose TheEnigmaBox: Build and Run Debug x64.
Close the running game before building changed source to avoid LNK1168.
MSBuild and MSVC Build Tools are sufficient; the full Visual Studio IDE is not required. If using the IDE, open TheEnigmaBox.sln, select Debug | x64, build and press Ctrl+F5.

Verified tools: MSBuild 18.8.2, MSVC v143/compiler 19.44.35228, Windows SDK 10.0.26100.0. The project retains its conditional v170 C++ targets fallback for minimal Build Tools 2026 installations. Debug uses /MDd. Release is configured but untested.

## Controls and sequence
The application opens with a title screen. Press ENTER to start Puzzle 1; N also starts a new game directly. Click the graphics window to focus it. Tab selects; Q/E turns one quarter-turn; H toggles an optional stage-specific hint. Keys 1-6 select front/right/back/left/top/bottom; 7 selects a front close-up; 8 selects a distant overview. + (or =) zooms in, - zooms out. Mouse left-drag rotates; R resets only the camera orientation and distance; Esc exits. N starts a new game from ANY stage, including animations and the ending. It resets all puzzle states, selections, hints, doors, animation progress and camera. R remains camera-only. No save files or randomness.

### Puzzle 1: Symbol Rings
Read the three letters at the fixed TOP markers, ordered OUTER, MIDDLE, INNER. The outer band is brass, middle cyan, inner silver; a pale side indicator marks the selected band and the HUD names it.
View 2 shows the short right-face record; view 1 shows the lock. H gives guidance without changing the states or displaying the solution automatically. TOP letters are also repeated in the HUD.
The clue plaque sits close to the right wall, towards the rear. Bitmap face text is shown only near face-on views to avoid floating text crossing other faces at oblique angles. The HUD remains screen-aligned. The HUD now wraps at words, measures text before reserving its backing bands, and uses a smaller bitmap font on compact windows. Below 320x300 it asks you to enlarge the window. Default 1100x760 is recommended for clear 3D geometry.
Solving turns the lock green and opens the first panel to 110 degrees. Puzzle 2 is neither drawn nor controllable until that animation finishes. A blank backing tray can be seen during opening.

### Puzzle 2: Mechanical Gears
Three independent four-position gears, read left to right. Match each WHITE pointer (attached to the rotating gear) to its CYAN target (fixed to the panel). A gold underline marks the selected gear. The HUD reports gear selection and pointer directions. E turns clockwise, Q counterclockwise; no gear physics or coupling is simulated.
On success, the gears turn green and the tray folds down to 100 degrees. It reveals the Energy Paths grid. Puzzle 3 is enabled only after this tray finishes opening. Puzzle input is locked during animations and after completion; camera and N remain available.

### Puzzle 3: Energy Paths
A 3x3 row-major grid, numbered 1-9 from top-left. Source is the cyan block at the LEFT of the top row. Receiver is the diamond at the RIGHT of the bottom row. Use front view (1).
Arrow keys move the selected gold frame, stopping at grid edges. Q/E rotate by 90 degrees (E clockwise); Tab is unused in this stage. H explains the snake route. Cyan paths show the correctly connected prefix from the source; bronze paths are inactive.
The route visits every tile: top row left-to-right, down at the right edge, middle row right-to-left, down at the left edge, bottom row left-to-right. Logic checks the two required ports of each tile along that fixed route; no graph search, physics or external solver. Straight paths accept equivalent 180-degree orientations.

### Final ending
After the route connects, a timer fills the nine paths with cyan in order. Then two inner panels slide apart and the top lid lifts, revealing a bright cyan sphere with a pale highlight at the center. The glow is simulated with simple lit/unlit colored spheres, not bloom/shaders/particles. The game shows THE ENIGMA BOX SOLVED and Press N to play again. There is no audio or countdown.

### Test solutions (spoilers)
- Rings: C / A / D. From a fresh start: E, E, Tab, Tab, Q. Wait for the panel to finish opening.
- Gears: RIGHT / DOWN / LEFT, relative to the front view. Initial pointers are all UP. Then E, Tab, E, E, Tab, Q. Wait for the tray to finish opening.

- Energy Paths: starting from its initial zero rotations, E-turn counts per tile (rows top-to-bottom):

  | 1 | 1 | 2 |
  |---|---|---|
  | 1 | 1 | 3 |
  | 0 | 1 | 1 |

  These counts are orientations, not tile numbers. Base straight is UP/DOWN; base corner is UP/RIGHT. All tiles start at orientation 0; the initial board is unsolved.
  Exact sequence starting with tile 1 selected: **E, Right, E, Right, E, E, Down, Q, Left, E, Left, E, Down, Right, E, Right, E**. Wait for the final animation.

## Dependencies and diagnostics
Only the supplied FreeGLUT headers, lib/freeglut.lib and bin/freeglut.dll are used. The build copies the DLL beside x64/Debug/TheEnigmaBox.exe. Windows/MSVC supply OpenGL, GLU and the CRT; Debug requires Microsoft debug runtime DLLs. No CG01 paths or new third-party dependencies.
Console subsystem is preserved for diagnostics. VS Code process tasks run the EXE directly in their task terminal, not through a browser. An empty console can accompany a direct launch; it is separate from the graphics window.
include/lib/bin are required dependencies; obj contains incremental-build files; x64/Debug holds the working executable, runtime DLL and debug symbols. Nothing in CG01 is modified.

## Verification limits
User previously completed Puzzles 1 and 2 and saw the second compartment open. Regression tests cover both 64-state spaces, the Energy Paths route, all four stages, timers, reset and camera controls. Later game-window captures confirmed the exposed sliders, guide, hint feedback and final victory frame with the gemstone inside the box. Detailed visual motion and human-operated input still need a manual demonstration. See VALIDATION.md.

## Phase 4: camera and visual polish
Completed: modestly brighter fixed-function ambient/fill lighting, reduced material glare, a dark blue-grey clear background, measured word-wrapped bitmap instructions, opaque HUD backing using existing cube primitives, and short success messages during existing opening animations. Indicator colors and puzzle geometry remain intact.
Start screen: THE ENIGMA BOX / A 3D Mechanical Puzzle Game / Press ENTER to Start. It is a presentation gate, not a new puzzle stage. Enter calls the existing newGame function. N still restarts directly into Puzzle 1 from gameplay, transitions and the ending; its implementation is unchanged. Esc works from title and gameplay. Puzzle input is ignored on the title screen.
Skipped: mouse-wheel zoom. The accessible instructor example demonstrates left-button drag with glutMouseFunc/glutMotionFunc and a fixed gluLookAt camera; it does not demonstrate a wheel callback or wheel-driven camera calculations. Header availability is not evidence of course approval. No new wheel callback or button-number workaround was introduced. That earlier phase retained distance 8.5. The subsequent keyboard-camera update below adds bounded +/- zoom; mouse-wheel zoom remains absent.
Course basis: instructor main.cpp demonstrates glLightfv/glMaterialfv, bitmap text and gluOrtho2D, keyboard and drag callbacks. Background change only adjusts the existing approved glClearColor values. Title and success text reuse those methods and the already approved animation stage timings. No new rendering API, UI library or dependency.
At the Phase 4 update, Debug x64 build, puzzle regressions, title/Enter/N gating, event-loop Esc and OpenGL drawing at several sizes passed programmatic checks. Mouse-wheel zoom was intentionally absent; keyboard +/- zoom was implemented. Subsequent sections record the later game-window captures and current final-audit results.
## Current camera and start menu
- 7: fixed front close-up, pitch/yaw 0/0, distance 6.4. The same origin target safely shows the closed lock or the exposed compartment after its doors open. It does not move through closed panels.
- 8: fixed distant overview, pitch/yaw 22/-32, distance 13.5. Shows the complete opening sequence.
- + or =: zoom in by 0.35 units per key event. -: zoom out by 0.35. Distance clamps at 5.8 and 16.0. Zoom works with every preset and stage, including the final screen; 1-6 retain the current distance, while 7/8 select their named distances.
- Numpad + and - use the same character callback when FreeGLUT/Windows delivers those characters. No platform-specific key API was added; physical numpad behavior remains manually unverified.
- R: restore overview 22/-32 and distance 8.5 without changing puzzle progress. N: existing full restart, now also resetting camera distance to 8.5.
- Presets are immediate. No new camera animation timer, wheel callback, collision system or camera library.

Camera remains outside a conservative radius of 3.6 units enclosing the animated geometry; even the minimum distance leaves more than the 0.5-unit near-plane clearance. The close-up may crop outer details at extreme user rotations, but cannot enter panels. Front view 7 is intended for puzzle inspection. Distant view is checked against the conservative bound; actual visual usefulness still needs user review.

## Gemstone chamber placement correction
The gem is drawn in the box's local coordinates: `drawBox` calls the front face at identity, `drawFrontLock` calls `drawGearCompartment`, and `drawEnergyCompartment` draws the gem before the gear tray and hinged front panel transforms. The gem mesh has a vertical half-height of 0.42. The inner floor top is y=-0.86 and, during the reveal, the raised roof underside is y=1.66. The previous center y=0.90 therefore put the gem's top at y=1.32, above the chamber midpoint and close to the upper frame in the front view.
The gemstone now starts at center y=-0.40 (its bottom tip is 0.04 above the floor), then follows a smoothstep rise to chamber center y=0.40 over 120 timer ticks (~1.92 s). At the end its mesh spans y=-0.02..0.82: 0.84 clearance to the floor and roof and 0.12 below the upper frame rail. Its gentle rotation, cyan facet materials, panel sequence, camera and puzzle solutions are unchanged. The complete cinematic remains about 8.45 seconds.
Earlier gemstone validation: Debug x64 compilation succeeded with MSVC v143 into `obj/validation/build` because an already-running `x64/Debug/TheEnigmaBox.exe` held the normal output file open. That three-puzzle test passed at the time. The current four-puzzle version builds to the normal `x64/Debug` location as documented below.
The CRT `abort()` was reproduced as a failed assertion in the old regression harness: it expected the Energy Paths solution to enter `FLOWING` immediately, but the current cinematic correctly enters `REACTIVATING`, and its 8.45-second animation exceeded the harness's old 5-second wait. The harness now asserts `REACTIVATING`, waits up to 12 seconds for `FINISHED`, and checks that camera input stays locked during the cinematic; it passes. Separately, launching the older `cinematic_test.exe` without the FreeGLUT DLL directory returned Windows status `0xC0000135` (missing `freeglut.dll`) with no assertion output. Adding `bin` to `PATH` made it pass. The DLL search failure and stale assertion were separate test issues; neither indicates a reproduced game runtime defect.

## Puzzle 4: Mechanical Sequence Lock
Solving Energy Paths now slides its panel aside and reveals three brass sliders. In front view (1 or 7), use **Tab** to select a slider, **Q** to move it up, **E** to move it down, and **Space** to activate it. Each slider has TOP, MIDDLE and BOTTOM positions. View **4** shows the clue on the left face; **H** provides a reminder. The solution is **left BOTTOM, center TOP, right MIDDLE**, then activate **center, left, right** (2, 1, 3). A wrong position or order clears activation progress but keeps slider positions, so try again without restarting. Moving a slider after activation also clears the order. Yellow marks the selection; cyan marks successful activations. The fourth panel opens before the existing final cinematic begins.
The familiar camera keys 1–8, +/- zoom, drag rotation, R camera reset, N full restart and Esc remain. No additional library or asset is needed. Debug x64 now builds to the normal `x64/Debug/TheEnigmaBox.exe` with MSVC v143. Focused current-source validation passed all four solutions, incorrect order/position recovery, fourth-panel opening, full final cinematic, N during opening, camera keys and OpenGL error checks. Actual game-window captures confirmed the three sliders, the shortened left-face clue in view 4, and the victory frame with the gemstone after solving the fourth lock. Physical mouse and keyboard use by a person remains unverified.
The 3D viewport now excludes measured HUD bands, so text does not cover the puzzle. Perspective preserves a 45-degree field on the shorter viewport dimension, including tall windows. This is the same gluPerspective/gluLookAt/viewport technique with basic scalar calculations. Extremely small windows show an enlarge-window prompt.
The start menu uses a centered dark panel, brass frame/corner studs, existing bitmap fonts, a cyan ENTER TO START strip and compact control help. No external fonts, images, UI framework or assets. Enter/N startup behavior and all puzzle solutions remain unchanged.
## Corrected inspection camera and menu
View 7 now places the eye slightly to the right and above center at (0.35, 0.20, 4.8), looking at the current puzzle depth: ring lock z=1.10, exposed gears z=0.82, or energy grid/core z=0.55. The eye remains outside the closed front panels; no geometry is hidden. Unlike front view 1, it changes both eye and target. During zoom it clamps to 4.6; other views clamp to 5.8. All views share the 16.0 maximum. Key 8 remains the 13.5 distant overview. R restores the normal overview and 8.5 distance; N still resets the full game and camera.
The start screen now shows only title, game subtitle, a short atmospheric line, ENTER TO START and ESC to Exit. A small lock motif uses existing transformed cubes; gameplay help appears after starting.
The camera calculations and stage-aware target passed programmatic checks. A later capture confirmed the default overview and victory framing; physical camera interaction and other angles still need manual inspection.
## Cinematic ending
After the Mechanical Sequence Lock opens, the solved ring bands and gear indicators light in sequence (their puzzle states stay solved), then the nine energy tiles illuminate along the route. The inner panels slide aside and the top lid rises. A turquoise eight-facet gemstone rises from the center and keeps turning gently after victory. The camera eases to a safe overview during the reveal. The existing cinematic uses the 16 ms FreeGLUT timer and lasts about 8.5 seconds, then shows THE ENIGMA BOX SOLVED. N restarts even during the reveal; Esc exits. Camera presets, zoom, drag and R resume after the final message.
The gem uses eight fixed-function lit triangles built in main.cpp; no asset, shader or library. A prior capture showed the gemstone inside the opened box at victory. Physical keyboard and mouse use during the cinematic still needs manual review.

## Player Guide and hints
Press **I** on the title screen, during any puzzle or animation, or after victory to open the four-page **Player Guide**. Use **Left/Right** to change pages. Press **I** or **Esc** to close it; with the guide closed, Esc exits normally. The guide explains objectives and controls without revealing solutions. Puzzle input is suspended while it is open. Animations continue safely in the background; opening the guide does not reset progress. The in-game HUD includes an `I: Player Guide` reminder.
Press **H** during a puzzle for its contextual hint. H shows the hint immediately, including after incorrect activation in Puzzle 4. The hint remains until the next puzzle action; that action then shows its own result. For the sequence lock, **Q moves UP**, **E moves DOWN**, **Tab selects**, and **Space activates**. `Sequence Progress` counts correct activations, while slider positions are shown separately. An incorrect position or order resets only sequence progress; slider positions stay put.
The normal Debug x64 build uses the VS Code task **TheEnigmaBox: Build Debug x64** (`Ctrl+Shift+B`), followed by **TheEnigmaBox: Run Debug x64** from *Terminal → Run Task*. The latest final-audit build succeeded at `x64/Debug/TheEnigmaBox.exe` with the existing v143 toolset. Two C4505 warnings in supplied FreeGLUT headers report unused internal functions; no project source warning or dependency change was found. See VALIDATION.md for test scope and remaining manual checks.

## Source layout
`main.cpp` contains FreeGLUT startup and callback registration. `Core/Game.*` owns shared state, puzzle checks, transitions and timer updates. `Core/Input.*` owns keyboard and mouse callbacks. `Graphics/Camera.cpp` contains camera setup, view rendering and reshape handling; `Graphics/GraphicsUtils.cpp` contains shared OpenGL drawing helpers. `Objects/EnigmaBox.*` contains the box and its puzzle geometry. `UI/Interface.*` contains HUD, title/player guide and lighting initialization. `Core/Game.h` declares shared state; the other headers declare module entry points. Puzzle geometry stays together because it shares the box transformation hierarchy.
