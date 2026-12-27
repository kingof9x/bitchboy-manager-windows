# bitchboy-manager-windows

A Windows port of the BitchBoy Manager Mac app ([kookly/BitchManager](https://github.com/kookly/BitchManager), v3.0.0).
It's written in C# / WPF on .NET 8 and builds as one `BitchManager.exe` that doesn't need anything else installed.

## Getting the app

Every push builds the exe on GitHub Actions (**Windows build**) and starts it once on a Windows machine as a crash check.
Open the latest run under [Actions](https://github.com/kingof9x/bitchboy-manager-windows/actions) and download the `BitchManager-win-x64` artifact.
Pull requests also get a **🧪 Test builds** comment with a direct download link.

To build it yourself, install the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0), then run:

```
dotnet publish BitchManager -c Release -r win-x64 --self-contained -p:PublishSingleFile=true
```

### Setup

1. Install [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html) and create two ports named exactly `BitchBoy Virtual Out` and `BitchBoy Virtual In`.
2. Plug in the BitchBoy and run `BitchManager.exe`.
3. If something goes wrong, the error is saved in `%APPDATA%\BitchManager\crash.log`.

## Tested so far

- [x] Installs and runs on Windows
- [x] MIDI in/out connectivity
- [x] Live button, slider and light feedback in the app

## Features to test

- [ ] Lights on the BitchBoy hardware follow the app (key colours, brightness)
- [ ] Mapping editor: right-click a key, then **Edit Mapping & Assignment** (note/CC, channel, colours, actions)
- [ ] Keystroke (QWERTY) macros type into other apps
- [ ] Script actions (run as PowerShell on Windows)
- [ ] Memory slots: save, switch, clone, reset, export and import
- [ ] Lighting FX modes and speed
- [ ] Custom FX studio: build, save and play frame and procedural shows
- [ ] Reactive key FX
- [ ] MIDI Router: send to other outputs, the loopMIDI virtual ports, **Test Chord**
- [ ] MIDI Filter
- [ ] Show Control (OSC / network listeners)
- [ ] Terminal
- [ ] Inspector HUD
- [ ] Themes and the Theme Studio
- [ ] Sound Studio (custom sounds)
- [ ] Modules: pop out to a window, dock back, spotlight, rearrange, resize the side columns
- [ ] Tutorial
- [ ] Undo/redo, copy/paste a control or colour
- [ ] Keyboard shortcuts (Mac ⌘ shortcuts use Ctrl)
- [ ] Settings and slots are still there after restarting the app
- [ ] Auto-updater (needs a release on this repo first)

## Work to do

- [ ] Add BitchBoy artwork
- [ ] Match the look to the original app
- [ ] Add a **Build and release** workflow so the auto-updater has releases to find
- [ ] The BitchBoy is found by its Windows device name containing "bitchboy". Check this on other PCs.
- [ ] Step-based lighting FX run about 20% slower than on the Mac
- [ ] A spotlit module doesn't resize when the window does
- [ ] Hardware LED updates are sent on the UI thread and could stutter with big FX
- [ ] The Inspector HUD popover can jump when the selection changes

## Differences from the Mac app

- **Virtual MIDI ports:** Windows can't create them itself, so loopMIDI provides them.
- **MIDI ports are one app at a time on Windows:** the app only opens the BitchBoy by default, and only sends routed MIDI to the outputs you tick in the MIDI Router.
- **AppleScript actions** run as PowerShell. Start a script with `cmd:` to run it with cmd.exe instead.
- **Shortcuts:** ⌘ becomes Ctrl, and the menu bar is inside the window.
- **Saved data** (slots, FX, themes, settings) is in `%APPDATA%\BitchManager`.
