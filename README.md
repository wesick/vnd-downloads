# VND downloads

## VND AMPS
Get the latest version from [Releases](https://github.com/wesick/vnd-downloads/releases/latest).

**Windows:** unzip and copy the `VND AMPS.vst3` folder to `C:\Program Files\Common Files\VST3`.

**Mac (Apple Silicon only):** unzip and copy `VND AMPS.vst3` to `~/Library/Audio/Plug-Ins/VST3`.
The plugin is not notarized by Apple, so macOS blocks it until you run this once in Terminal:

```
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/"VND AMPS.vst3"
```

Then restart your DAW. Later versions install with the Update button inside the plugin.

## VND DRUMS
Get it from [VND DRUMS 1.0.0](https://github.com/wesick/vnd-downloads/releases/tag/vnd-drums-v1.0.0).

**Windows:** download `VND-DRUMS-1.0.0-Windows-Setup.exe` and run it. It needs the internet: it downloads the three kits while installing. The DieAmond kit comes from the Update button inside the plugin.
