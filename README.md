<img width="950" height="238" alt="28252-crop0_29_1000_279-fstfwqxw-v4" src="https://github.com/user-attachments/assets/343e0d5f-3787-40b2-bd48-acc4bb7cd3e2" />

# Vitapsych-beta-0.1
(fnf psych engine for the ps vita) as simple as that 
PsychVita
A native PS Vita app that plays songs from Psych Engine format mods. Put mods in
`ux0:data/PsychEngine/mods`, pick a song, and play it with the Vita's buttons or touch screen.
PsychVita is not a conversion of the Psych Engine APK. Psych Engine is written in Haxe
(HaxeFlixel/Lime), which has no PS Vita target, so an APK cannot be turned into a VPK. PsychVita is a
from-scratch C++/SDL2 player that reads the same chart, week and mod folder formats. It is not affiliated
with Psych Engine, its authors, or Friday Night Funkin'.
Status (please read)
Part	State
Mod loader, chart parser, scoring/health/holds rules	Unit tested on a PC (`tests/run_tests.sh`)
Menus, rendering, audio clock, input	Run end to end on a PC under SDL's headless drivers (`tests/run_smoke.sh`): a full song is auto-played through real SDL events, 0 misses
`PsychVita.vpk`	Not built yet by the author, and not run on a Vita or in Vita3K. The CMake file, the CI workflow and the Vita-only code paths were written against VitaSDK conventions but never executed against the real SDK
Compatibility with real-world mods	Written from knowledge of the format; checked only against the bundled demo mod and test fixtures
So expect to fix a compile error or two on first build, and treat it as a first release. If something fails,
see If the build fails and Troubleshooting.
What it plays
Songs from every mod in `ux0:data/PsychEngine/mods/<ModName>/` (and from a shared `mods/data`, `mods/songs`, `mods/weeks`).
`pack.json` (name, colour, `runsGlobally`), `weeks/*.json` (song list, difficulties), `modsList.txt` (order and enabled state).
Charts at `data/<song>/<song>.json` and `data/<song>/<song>-<difficulty>.json`, both the older `{"song": {...}}`
layout and the newer flat one. BPM changes, held notes, `mustHitSection`, and Hurt Note mines are handled.
Audio at `songs/<song>/Inst.ogg` with `Voices.ogg` or `Voices-Player.ogg` + `Voices-Opponent.ogg`.
Ogg Vorbis only. Convert other formats with `ffmpeg -i Inst.mp3 -c:a libvorbis -q:a 4 Inst.ogg`.
Psych's hit windows (45 / 90 / 135 / 160 ms), scores, health, ratings, combo, ghost tapping, botplay, downscroll,
middlescroll, a scroll-speed override, and high scores per mod, song and difficulty.
What it does not do
No Lua or HScript, characters, stages or backgrounds, images, videos, cutscenes, or song events. Arrows and the
interface are drawn by the app itself. Note types other than Hurt Note play as normal notes. A mod that depends on
scripts for its gameplay will still show its songs, but plays them as plain charts.
Install on the Vita
Get `PsychVita.vpk` (see Building).
Copy it to the Vita and install it with VitaShell. It is a normal ("safe") homebrew app.
Start PsychVita. On the first launch it creates `ux0:data/PsychEngine/mods` and copies in a small demo mod
(`PsychVitaDemo`, one original song in three difficulties), so there is something to play straight away.
Copy mods into `ux0:data/PsychEngine/mods`, for example:
```
ux0:data/PsychEngine/
  settings.cfg            written by the Options screen
  scores.txt              high scores
  error.log               written only if the app cannot start
  mods/
    modsList.txt          optional: "ModFolder|1" per line (the Mods screen writes this)
    PsychVitaDemo/
    MyMod/
      pack.json
      weeks/myweek.json
      data/my-song/my-song.json          Normal chart
      data/my-song/my-song-hard.json     Hard chart
      songs/my-song/Inst.ogg
      songs/my-song/Voices.ogg
```
Delete a mod by deleting its folder. The demo is installed once; if you delete it, it stays deleted.
Controls
Where	Controls
Freeplay	Up/Down song, L/R jump 5 songs, Left/Right difficulty, Cross play, Start random song, Triangle mods, Select options
Mods	Up/Down, Cross enable/disable, L/R move up/down the load order, Circle or Start save and go back
Options	Up/Down, Left/Right change a value, Cross flips a switch, Circle or Start save and go back
In a song	D-pad or face buttons for the four lanes (Left/Square, Down/Cross, Up/Triangle, Right/Circle). The front touch screen is four columns: touch anywhere in a column. Start pauses
Pause	Up/Down, Cross confirm, Circle or Start resume
Results	Cross or Circle continue, Triangle retry
Options: downscroll, middlescroll, ghost tapping, botplay (scores are not saved), scroll speed (Chart or 1.0x to 4.0x),
audio offset (-200 to +200 ms in steps of 5), and Exit.
Building
Option A: let GitHub build it (no SDK install)
Create a GitHub repository and upload this folder, keeping the `.github` folder.
Open the Actions tab, wait for the Build workflow, and download the `PsychVita-vpk` artifact.
Option B: build it yourself
Install VitaSDK, then:
```sh
export VITASDK=/usr/local/vitasdk            # your install path
vdpm install sdl2 libogg libvorbis           # libraries (skip if already installed)
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
# result: build/PsychVita.vpk
```
Try mods on a PC first
`tools/build_desktop.sh` builds a desktop copy (needs g++, SDL2 and libvorbisfile). Then
`build-desktop/psychvita /path/to/PsychEngine` (a folder that contains `mods/`). Keyboard: arrows, Enter or Z confirm,
Esc or X back, A mods, Tab options, Space pause; in a song use D F J K or the arrows.
The same script builds `build-desktop/inspect`, a command line checker: `build-desktop/inspect /path/to/PsychEngine`
lists the mods, songs and difficulties it finds and what is wrong with them.
Troubleshooting
Notes feel late or early: Options > Audio offset. Raise it if you hit notes late, lower it if early. Bluetooth
headphones add a lot of delay.
A song does not show up: check that its mod is enabled on the Mods screen, and that the mod has either a week
file that lists the song or a `data/<song>/` folder with a chart. Songs without a week appear under "Other songs".
A song will not start: a message at the bottom of the screen says what is missing (the chart file, `Inst.ogg`).
"Could not open ... (needs Ogg Vorbis)" means the audio is not Ogg Vorbis: convert it with the ffmpeg command above.
The app closes right after starting: look for `ux0:data/PsychEngine/error.log`.
If the build fails
`fatal error: SDL2/SDL.h` or `vorbis/vorbisfile.h`: the VitaSDK packages are missing. Run `vdpm install sdl2 libogg libvorbis`.
`undefined reference to 'sceSomething'`: add the matching `SceSomething_stub` library to `target_link_libraries`
in `CMakeLists.txt`. `$VITASDK/bin/arm-vita-eabi-pkg-config --static --libs sdl2` lists what SDL itself needs.
Anything else: the compiler message names the file and line. The code is plain C++17 on SDL2, libvorbisfile and
POSIX file calls; the only Vita-specific parts are the `#ifdef __vita__` blocks in `src/app/main.cpp`,
`src/app/input.cpp` and `src/core/mods.cpp`.
Tests
```sh
tests/run_tests.sh    # JSON, mod loader, charts, settings, and ~740,000 gameplay checks (needs only g++)
tests/run_smoke.sh    # builds the whole app and plays a song headless (needs the SDL2 and libvorbisfile libraries)
python3 tools/make_demo_mod.py    # regenerates the demo mod (needs numpy, scipy and ffmpeg with libvorbis)
python3 tools/make_assets.py      # regenerates the LiveArea art (needs Pillow)
```
Source layout
```
src/core/   portable C++17, no SDL: JSON, chart parser, mod library, gameplay rules, filesystem helpers
src/app/    SDL2 app: menus (app.cpp), play field (play_view.cpp), software-drawn graphics (raster, gfx),
            Ogg streaming and the song clock (audio), input mapping, settings, main
sample/     the demo mod (also bundled into the VPK)
sce_sys/    LiveArea icon and background
tests/      unit tests, the end-to-end smoke test, stand-in SDL headers for machines without SDL development files
tools/      demo mod and art generators, desktop build script, mod folder checker
```
License
Copyright for ninjamuffin also shadow mario and Riveren. (funkin devs, psych engine crew and of course dezpoolcfw for vibe coding this)

<img width="590" height="338" alt="images" src="https://github.com/user-attachments/assets/199cf6b9-2649-4b0f-a83a-d767b4e45eb5" />
