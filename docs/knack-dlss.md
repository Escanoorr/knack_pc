# Knack: DLSS at the game's own resolution (experimental)

NVIDIA DLSS (DLAA: the render size is not lowered, so this makes the image cleaner, not faster) for
Knack, switched on from the in-game menu (Insert, Image tab, "DLSS (experimental)"). It is a module of its
own (`renderer_vulkan/vk_knack_dlss.*`, `host_shaders/knack_dlss.comp`) with a handful of hook lines in the
rasterizer; none of the God of War III upscaler (`vk_temporal_upscaler.*`, `docs/upscaler.md`) is used.

## What the game gives

Found in frame captures and in the dumped G-buffer shaders of 1.10 (the same engine in 1.00):

* The G-buffer pass has six colour targets and the scene depth (`D32S8`, normal depth: near 0, far 1).
  Colour target 5 is `R16G16F` and holds the game's velocity: every G-buffer pixel shader writes
  `current - previous` clip position (x/w, y/w, NDC), clamped to the half-float range. In the pixel shader the
  interpolated attribute at location 5 (the vertex shader output with the same inputs as `gl_Position`, so the
  current position) is added and the one at location 6 (made from a second set of transforms: the previous
  frame's) is subtracted. The vertex shaders use the previous view and the previous object transforms
  (skinning included), so animated objects are in it.
* The HDR scene colour is the `R16G16B16A16F` target drawn with that depth (sky, lighting, forward and
  transparent passes), full size.
* The post-processing chain follows: its first compute dispatch is shader `526df215` (once per frame,
  the same in every capture), then bloom/DoF-style computes, tone mapping to `R8G8B8A8`, the game's SMAA
  and the UI.

## What runs

* **Detection** (`OnTargets`, per draw): six or more colour targets with the sixth `R16G16F` and a depth is
  the G-buffer pass (scene depth and velocity). The tone-mapped image (the default) is the last single-target
  full-size `RGBA8` draw before the trigger (the tone mapping, then the objects drawn over it with the scene depth);
  in the experimental HDR mode it is the full-size `RGBA16F` target drawn with the scene depth instead. The scene depth
  is remembered between frames by guest address and size (image ids can be reused); everything else is per frame.
* **Jitter** (`DrawJitter`): a sub-pixel viewport shift (Halton 2,3, 8 phases) on every geometry draw
  (more than 6 indices or instanced) that uses the scene depth, from the Z pre-pass on, until DLSS has run:
  Z pre-pass, G-buffer, decals, sky, forward and transparent passes (and, on the tone-mapped image, the objects drawn
  over it with the scene depth). Shadow maps, half-size depth, full-screen composites, the rest of the
  post-processing and the UI are not shifted. The pre-pass and the G-buffer share the depth, so
  the jitter must be the same for both: the scene depth is known from the *previous* frame, and the first
  frame of a scene (or a new depth buffer) is left alone. The shift is a viewport shift, so the game's
  clip-space velocities stay jitter free.
* **Motion** (`knack_dlss.comp`, `MOTION_PASS`): the velocity target becomes DLSS motion vectors. DLSS wants
  render pixels, *previous minus current* (the programming guide: added to the pixel's position it gives where
  the pixel was), x right, y down; the game has *current minus previous* in NDC with y up, so the scale is
  `(-w/2, +h/2)`. Pixels at clear depth get 0.
* **DLSS** runs in front of the dispatch whose shader hash is `GOW3_KNACK_DLSS_BEFORE_CS` (default `5c718000`,
  the game's SMAA, on the tone-mapped image; `526df215` with `GOW3_KNACK_DLSS_LDR=0`), through the same bridge as the other upscaler (`vk_dlss.*`, `gpu/dlss_bridge`), at scale 1.0 (DLAA); the HDR
  mode tells DLSS the input is linear HDR and leaves the exposure to its automatic mode. **Render preset**: `knack_dlss_preset` / menu (K = 11 default, J = 10, 0 = the
  driver's default), passed on to NGX for every quality mode.
* **Merge** (`MERGE_PASS`): DLSS's colour replaces the RGB of the image it ran on (RGBA8, or RGBA16F in the HDR mode),
  its alpha stays; the game's SMAA and UI (and, in the HDR mode, the whole post-processing) then follow as always.

The game's own anti-aliasing is FXAA, and it runs *after* DLSS: the post-tonemap chain is the tone mapping (`ca24c69d`),
objects drawn over it, the compute `5c718000` (a copy of the image into an auxiliary one, R and B swapped), a full-screen
pass `4bab0bac` that reads that copy and writes the image back (43 texture samples along edges, constants 0.125, 1/24,
0.75: FXAA), and a final composition (`9ab7e73e`) into the UI target. DLSS in front of `5c718000` therefore gave a
smoothed image that FXAA then blurred a second time; `KnackDlss::SkipDraw` (called from `Rasterizer::DrawRecord`, next to the
diagnostic `SkippedDraw`) skips that pass in every frame in which DLSS has run, so DLSS is the anti-aliasing and the
composition reads its image. Frames without DLSS (menus, DLSS off) keep the game's FXAA.

Sharpness: measured on aligned, same-content background regions of an RTX 2060 Super (static camera), the first
tone-mapped-image version was 21-23% *softer* than the game without DLSS (Laplacian variance 0.77-0.79 of it). The guide
names two usual causes of that, the jitter handed to DLSS with a wrong sign or axis and the missing negative texture LOD
bias; both are switchable (`GOW3_KNACK_DLSS_FLIP_JITTER[_X|_Y]`, `_SWAP_JITTER`, `_MIP_BIAS`) to be measured one by one.

Known limits of this first stage: DLSS gives a cleaner image, not a faster one (it costs about 3 ms at 2560x1080 on an
RTX 2060 Super; a faster frame needs a lower internal resolution, which is not done); bloom, depth of field and the
half-size effects are made before DLSS and see the aliased image; objects drawn after the tone mapping have no
velocity of their own; sky and particles have no velocity of their own (the sky is zero), so
fast camera turns can leave a trace on them; there is no reactive mask; no scene-cut detection (a gap of more
than 250 ms restarts the history).

## Settings

`gow3.ini` / environment (the environment wins at start): `knack_dlss` (`GOW3_KNACK_DLSS`, 0 or 1),
`knack_dlss_preset` (`GOW3_KNACK_DLSS_PRESET`: 0, 10 or 11). Environment only, for testing:

* `GOW3_KNACK_DLSS_BEFORE_CS=<hex hash>`: another compute dispatch to run in front of.
* `GOW3_KNACK_DLSS_FLIP_MV=1`, or `_FLIP_MV_X=1` / `_FLIP_MV_Y=1`: motion vectors with the other sign.
* `GOW3_KNACK_DLSS_FLIP_JITTER=1`, or `_FLIP_JITTER_X=1` / `_FLIP_JITTER_Y=1`: the jitter handed to DLSS with the
  other sign (the rendering itself is not changed).
* `GOW3_KNACK_DLSS_KEEP_FXAA=1`: keep the game's own FXAA pass (skipped by default while DLSS runs, see below);
  `GOW3_KNACK_DLSS_FXAA_PS=<hex hash>` names another pixel shader to skip.
* `GOW3_KNACK_DLSS_MIP_BIAS=<float>`: the texture LOD bias for scene draws (default -1.0, the DLSS guide's
  log2(render / display) - 1 for DLAA; 0 turns it off). Given to every draw that uses the scene depth, the Z
  pre-pass too, so alpha-tested edges agree (`Rasterizer::BindResources` asks `KnackDlss::SceneMipBias`).
* `GOW3_KNACK_DLSS_SWAP_JITTER=1`: jitter x and y exchanged when handed to DLSS.
* `GOW3_KNACK_DLSS_DEBUG=1`: shows the motion vectors DLSS gets instead of the image, signed (grey = none, redder =
  to the right, cyan = left, greener = down, magenta = up, 16 px = full); `=2` shows the magnitude.
* `GOW3_KNACK_DLSS_DEBUG=3` split screen (DLSS on the left half, the game's own frame on the right, a bright line
  between) and `=4` the difference |DLSS - game| (brighter = DLSS changed more): both show the effect of DLSS inside one image.
* `GOW3_KNACK_DLSS_LDR=0` (experimental): DLSS on the HDR scene colour in front of the post-processing (compute
  `526df215`) instead of on the tone-mapped 8-bit image in front of the game's SMAA (compute `5c718000`, seen once
  per frame in every capture), which is the default. Tested on an RTX 2060 Super: the HDR mode turns bright emissive
  parts saturated green (only in the DLSS half of a split-screen print: thousands of pixels against a handful) and puts
  colour fringes on edges; the tone-mapped image has neither.
* `GOW3_KNACK_DLSS_HDR=0`: DLSS told the HDR scene colour is not HDR (to see whether the colours change).
* `GOW3_KNACK_DLSS_TEST=bigjitter`: no DLSS, jitter 16 times larger: everything that is drawn with the scene depth must
  shake together; whatever does not shake with the rest is not being jittered.
* `GOW3_KNACK_DLSS_TEST=nojitter|nomotion|nodlss`: no jitter at all, zero motion vectors, or the jitter and the motion
  conversion without running DLSS (the image is the jittered frame as it is): tells which input is the problem.

## Log lines (`last_run.log`)

`DLSS: ready` (the bridge and NVIDIA's DLL were found; `DLSS ... preset 11` follows when the feature is made),
`KnackDlss: scene found, WxH`, `KnackDlss: running, WxH, preset N; motion ..., jitter ...`, `KnackDlss: mode ...`,
`KnackDlss: last 600 frames of the 3D scene: DLSS ran in N, history restarted N times, ...` (counters: how often
DLSS ran, how often its history was reset, jittered draws per frame, display-buffer draws ignored), `KnackDlss: the 3D scene is drawn but
the compute dispatch ... never came`, `KnackDlss: the scene images do not fit: ...`, `KnackDlss: DLSS failed`.
The menu shows the same as "DLSS status".

## Runtime files and building

DLSS needs `gow3_dlss.dll` (the bridge, MSVC) and NVIDIA's `nvngx_dlss.dll` next to `gow3-probe.exe`
(`bin/` in the Windows package). `package.sh` refuses to ship NVIDIA's DLL, so the workflow **Knack DLSS
runtime** (`.github/workflows/knack-dlss-runtime.yml`) builds both on a Windows runner and keeps them as an
artifact, for personal use (NVIDIA's licence). The package itself is the regular **Windows zip** workflow.

## Carrying it to a newer project version

The change is small and separate: new files `vk_knack_dlss.*`, `knack_dlss.comp`, this document and the workflow;
and a few lines in `vk_rasterizer.{h,cpp}` (include, member, construction, one call at the end of
`PrepareRenderState`, the display-pass check, the jitter in the two draw paths, the dispatch), `vk_dlss.{h,cpp}`
(the preset), `gow3_settings.{h,cpp}` (three fields, two keys), `gow3_overlay.cpp` (the Image tab section),
`gpu/CMakeLists.txt` (two shader lines). `git diff` of the commit shows exactly those; the shader hashes are
the game's, so they stay valid across versions of the port.

## Diagnosing with NVIDIA's debug overlay

The SDK's *dev* library (`lib/Windows_x86_64/dev/nvngx_dlss.dll`, kept in the runtime artifact under `dev-debug/`;
it draws a watermark) has an on-screen overlay and hotkeys (DLSS Programming Guide, section 8): Ctrl+Alt+F12
cycles the view (input colour, motion vectors, depth, jitter plot), Ctrl+Alt+F9 tries the jitter sign / axis
configurations, Ctrl+Alt+F6 is the accumulation test for a still scene. Put it over `nvngx_dlss.dll` only for the test.
