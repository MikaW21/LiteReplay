# Retro Edition 1.0 — 2026-11-17

## Supplemental encoder checks

- The packaged codec probe found all eight expected encoders and enumerated the Intel HD Graphics 5500 display. The 227 files in the delivery manifest passed SHA-256 verification before this documentation update.
- On Windows 10 22H2, a separate harness fed 30 generated NV12 frames through the packaged FFmpeg DLLs. Media Foundation software H.264 produced 30 packets at 640×360 and 30 packets at 1280×720, the latter at 30 fps and a configured bitrate of 6 Mbps.
- Intel Media Foundation hardware H.264 crashed during encoder initialization at both tested sizes. Windows logged an access violation (0xc0000005) in the Intel component `mfx_mft_h264ve_64.dll` version 7.16.10.20.
- NVENC startup failed because the bundled encoder could not load `nvEncodeAPI64.dll` on this host. FFmpeg reported a minimum driver version of 551.76 for that encoder build.
- These checks exercised encoding of generated input. Desktop acquisition, audio synchronization, game recording, and Windows 11 remain unverified.

## Initial release checks

- Windows x64 release compiled and linked. Runtime smoke host: Windows 10 22H2 build 19045.
- An isolated copy of the Win32 app exercised multi-window opening, title dragging, maximize/restore, taskbar minimize/restore, desktop mode, and pixel icon creation. The Start item received owner-draw measure handling. The live desktop tool was denied permission to launch the isolated application, so interactive capture was not performed.
- Media Explorer loaded a generated MPEG-4/AAC clip, populated all four columns and passed it to the editor with audio metadata. Both timeline lanes and the existing performance-layout and screenshot settings controls were available.
- The hidden DOS panel unlocked through repeated version clicks. PIXEL started the animation and wrote its achievement. Usage count persisted; closing the panel hid it.
- An isolated blank desktop measured approximately 13.1 MiB working set with zero CPU ticks over the 2.5 s sample; this is a short idle sample, not a typical workload benchmark.
- Existing suite, options/monitor, media catalog, editor core, editor history, editor preview, and core tests passed. The original segment argument builder and bundled FFmpeg CPU path produced a 160×90 video with audio and 1.25 s duration from the test clip.
- SHA-256 comparison against Editor7 confirmed engine, video, audio, core, editor core/process/probe and desktop performance source files are byte-identical. Windows 11, actual game recording and hardware encoder behavior were not independently exercised on this host.

Historical validation follows.

# Editor Preview 7 — 2026-11-17

- Windows x64 release compiled and linked. Existing suite tests and Chinese/English catalog checks passed.
- In an isolated Windows process, native mouse messages moved the CPU card on both axes without moving the GPU card. Tested grouped fallback, mouse capture, post-save click-through, overlay visibility, separate presets, and coordinate restoration in a new process.
- Six theme choices, the Classic 98 status area, and both new theme selections passed the isolated window-state check. Key text/palette pairs meet 4.5:1 in the source palettes.
- Physical multi-monitor dragging and interactive screenshot review were not exercised.

Earlier validation follows.

# Editor Preview 6 — 2026-11-17

- Windows x64 application rebuilt with WinLibs GCC 16.2.0.
- Existing suite_tests passed, including Chinese and English language catalog parity.
- Two isolated Windows GUI-process runs exercised all four Settings selections, persistence across process launches, language changes, hotkey field retention, and the same desktop performance overlay remaining visible through each switch.
- Offscreen GDI checks confirmed sidebar, primary button, settings swatch, classic/carbon heading bands and the Classic 98 overlay header. Key palette text pairs passed a 4.5:1 contrast check.
- Full interactive visual inspection on the user desktop and capture/encoding hardware measurements were not part of this check.

The following entries document earlier releases.

# Editor Preview 5 — 2026-11-17

- Windows x64 release compiled and linked. New LiteReplay.exe replaces the Editor4 EXE in this copy.
- Windows sampling probe returned system CPU, four logical CPUs, physical RAM, GPU load, dedicated memory counters, disk, network, CPU clock, and selected-process CPU/RAM.
- An isolated shell instance exercised overlay creation, topmost/layered/click-through styles, visibility with the main window hidden, unlock, preset save and hide. The existing Editor4 instance remained open. Screenshot capture was unavailable in the desktop automation environment.
- A disposable child process passed the priority/affinity change and restoration check.
- Intel-signed PresentMon 2.3.1 launched, but Windows denied ETW session creation for the current account. Real game FPS, frame times, sensor temperatures, exclusive fullscreen and multi-monitor dragging remain unverified here.
- A synthetic PresentMon CSV pipe produced the expected 50 FPS, 20 ms and 50 FPS for 1% low.
- The existing options_monitor_tests, suite_tests and core_tests passed.

The entries below document earlier releases.
# UI Preview 1 — 2026-11-13

Software by Yuzi_Lj

25 portable build/run commands passed: 12 C++ programs plus 7 Python unittest cases. Windows x64 cross-build with MinGW GCC 14 POSIX passed (ui1-windows-build.log). No Windows GUI execution, visual screenshot, keyboard/DPI/accessibility runtime acceptance, GPU export or performance measurement. UI changes preserve recorder source and FFmpeg DLLs against HF2; manifests record hashes. Historical media tests below are not new UI/runtime results.

# Phase3a Hotfix 2 — 2026-11-10

Software by Yuzi_Lj

User screenshot confirms HF1 still failed in SetStartStopPosition. HF2 removes that call and uses absolute source seeking and active-timer end detection. Windows runtime and source-video reproduction remain unverified. Existing export integration evidence below is historical; export code unchanged. Current result: 12 C++ test programs and 7 Python cases passed (25 build/run commands, zero failures); Windows x64 cross-build passed. Logs accompany this package.

# Phase3a Hotfix 1 — 2026-11-10

软件由 Yuzi_Lj 制作 / Software by Yuzi_Lj

12 C++ test programs + 7 Python cases passed (25 build/run commands, 0 failures). New editor_preview_tests exercise duration mismatch, relative seek, end clamping, non-finite values and empty ranges. No Windows/MFPlay runtime or supplied failing-video reproduction; the screenshot alone does not prove a unique cause. Existing media integration results below are from Phase3a, not rerun because export code is unchanged. See phase3a-hotfix1-windows-build.log for cross-build result.

# Phase3a validation — 2026-11-09

软件由 Yuzi_Lj 制作 / Software by Yuzi_Lj

## Executed

- 11 portable C++ test programs compiled and passed, plus 7 Python unittest cases: 23 successful build/run commands. See portable-results.json.
- Editor project roundtrip, input rejection, quoting, export arguments, HEVC selection, bounded history and stream-copy constraints passed.
- Linux host FFmpeg integration: exact C++ segment arguments tested on mixed audio/no-audio inputs, trim, scale, frame rate, concatenation, volume attenuation, silence, full decoding and source/existing-output protection. editor-media-integration.log.
- Linux stream-copy integration: exact C++ arguments, unchanged output codec, complete decode, source preservation and overwrite refusal passed. editor-copy-integration.log. Arbitrary frame-accurate cut boundaries are not claimed.
- Windows x64 application and diagnostic cross-compilation passed. phase3a-windows-build.log. PE dependencies and binary SHA-256 recorded.
- Recording engine source and recording DLLs are unchanged from Phase2c. Editor CLI tools are reused byte-for-byte from audited LiteCut 0.1, with source/build/license provenance retained.

## Not executed

Windows editor GUI/layout, MFPlay preview, system dialogs, autosave filesystem recovery, child-process cancel/priority, actual NVENC H.264/HEVC export, AMD/Intel recording regression, clipboard paste, and application performance/endurance remain unverified here. Linux CPU tests do not validate Windows hardware behavior.

User reported the earlier screenshot feature works; device and coverage were unspecified. No new Windows lab result is inferred from that feedback. Phase 3a is a functional-code development preview, not completion of all Phase 3 requirements. BGM, titles, speed changes, proxy, pause/resume and full multi-track editing are not implemented.

No CPU/RAM/GPU/disk target is claimed achieved. Count all processes including ffmpeg/ffprobe and Windows codec processes during real testing. Follow docs/PHASE3.md for manual acceptance.




