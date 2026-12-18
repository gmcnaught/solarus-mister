# Plan: switch solarus-mister to Solarus 2.1.4 on Pinedra GPU's ES2 core

Goal: ship Solarus the way Maldita v0.5.1 ships. The engine is 2.1.4 with our 9 speed patches, drawing through EGL, Mesa's pinedra driver and Pinedra's SDL. The core is Pinedra's ES2 core renamed "Solarus". The fabric core and the 1.6 engine leave the release.

## Starting point
- Speed patches 0001–0009: `mfgpu2-fit/mesa/solarus/` (they run on Solarus 2.1.4).
- Results so far: Book of Mudora town 45.0 → 18.4 ms a frame; other maps 17–18 ms; about 5% of frames at 34 ms; the GPU is the limit.
- solarus-mister already has a 2.x build path (`scripts/build_engine2.sh`, `patches/series2`, `SOLARUS_ENGINE=2`), but it is the fabric 2.x engine.
- The core, Mesa driver and SDL are the same pinedra-gpu 7631283 files Maldita vendors in `release/pinedra-es2/`.

## Steps
1. Branch `feat/pinedra-es2` in solarus-mister. Keep the 1.6/fabric path building until step 9 passes.
2. Engine: build 2.1.4 in the pinedra-arm image against Pinedra's SDL2 headers (`runtime/sdl2`) and LuaJIT.
   - Apply 0001–0009 as `patches/series21`, checked with the same export round-trip test.
3. Decide the GL flavour. The 2.1.4 runs were built with `SOLARUS_GL_ES=OFF` (desktop GL 2.1), but Maldita's Mesa ships no libGL.so.1.
   - Either build `SOLARUS_GL_ES=ON`, or add libGL to the vendored Mesa. Measure both in the town scene and keep the faster one.
4. Carry over only the MiSTer patches 2.1.4 still needs from the 1.6 series:
   - SIGTERM clean exit (0017);
   - the quest start and exit hooks;
   - saves under `HOME=/media/fat/saves/Solarus`.
   - The blitter renderer, DDR video, audio and input hooks are dropped.
5. Video: use Pinedra SDL's own video driver (`SDL_VIDEODRIVER=pinedra` or unset) instead of the test rig's offscreen driver and its resize patch.
   - Window at the quest's size (416×240 for Book of Mudora), enlarged by the core's scaler.
6. Audio: Solarus uses OpenAL. Ship Pinedra's `libopenal.so.1`, whose SDL2 backend plays through `/dev/MrAudio`.
   - The earlier test ran `-no-audio`, because OpenAL found no ALSA device.
7. Input: pads arrive as SDL's "MiSTer gamepad". Map its A/B/X/Y/L/R/Select/Start onto the quest actions in place of `mister_controls.h`, and keep `controls.cfg` per quest.
8. Core: Pinedra 7631283 with its configuration string changed:
   - name `Solarus`;
   - `SC0,SOL,Load Quest;`, so the platform's `[launch.select]` still reads `config/Solarus.s0`;
   - `T[25],Restart Quest;`.
   - Drop the fabric-only options: CRT H/V position, 224p crop, FPS overlay. They used status bits Pinedra owns.
   - Check on the device that MiSTer still records the `.sol` pick with this core.
9. Port files: `mister-port.toml` moves to profile `pinedra-es2` with the EGL/SDL env. The ready line becomes the engine's renderer log.
   - `[launch] extra` deletes older dated `Solarus_*.rbf`.
   - Bundle script, release workflow and deploy.py follow Maldita's v0.5.x changes, with the same SHA256SUMS and string gates.
10. Platform: add "Solarus" to the `pinedra-es2` profile's cores and retire `solarus-fabric`, in a mister-hybrid-platform PR.

## Verification on .62, then .81
- Upgrade over the current Solarus release and a fresh install. Both must start a quest from Load Quest, from the Cores entry and from the Scripts entry.
- Town, maps 20/50/100, map change and pause menu: frame times close to the findings (about 17–19 ms).
- Sound plays at the right pitch, the pad drives the hero, Restart Quest works.
- A full play session of Book of Mudora.
- At least one more quest, and that 1.6 saves still load in 2.1.4.
- Known gap: Hyrule's Adventure's `blur` shader mixes int and float, which GLSL ES rejects. List it as unsupported or patch the quest.

## Open questions
- Which quests ship in the bundle, and whether any depend on 1.6-only behaviour.
- Whether the remaining 5% of 34 ms frames is acceptable for release, or needs the camera-copy saving (about 4 ms) first.

## References
- Speed patches and measurements: `../mfgpu2-fit` @ 441ad15, `mesa/solarus/0001-0009*.patch`, `doc/findings/2026-12-16-solarus-speed.md`, `doc/findings/2026-12-15-device-games.md`; build recipe `mesa/solarus/build_desktop.sh`; device runners `mesa/device/{app,zb}.sh`.
- Driver history: `mfgpu2-fit/doc/plans/2026-12-16-upstream-driver.md`. `mesa/mfgpu2` was merged into catallo/pinedra-gpu as `driver/es2/` (076df63).
- Reference port: `../maldita.castilla-mister` v0.5.1. See `release/pinedra-es2/` (vendored core, Mesa, SDL, SOURCE.txt, SHA256SUMS), `mister-port.toml`, `dist/launch-extra.sh`, `scripts/release/assemble_bundle.sh`, and PRs maldita#68 (ES2 switch) and #69 (Pinedra SDL for input).
- Input lesson from Maldita v0.5.0: MiSTer grabs every pad. Only Pinedra SDL from 076df63 on reads the pads through the core ("MiSTer gamepad"). MiSTer's stock `/usr/lib` SDL sees the pad but gets no events.
- Screenshots: MiSTer's `screenshot` command saves noise on Pinedra cores (pinedra-gpu `doc/FRAMEWORK_INTERFACE.md` §21). Capture with pinedra-collection's `ports/launcher/pinedra_shot.py - out.png` instead.
