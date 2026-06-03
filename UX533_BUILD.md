# UX533 ALC294 layout533 build notes

This source tree adds a custom ALC294 layout for ASUS UX533.

Codec facts from `codec_dump.txt`:

- Codec: Realtek ALC294
- Codec ID: `0x10ec0294`
- Subsystem ID: `0x104314a1`
- Speaker pin: `0x17`, default route `0x03 -> 0x17`
- Headphone pin: `0x21`, available routes `0x02` and `0x03`

Why this version uses DAC `0x03` for headphones:

- `layout-id 44` works for speakers, so `0x03 -> 0x17` is kept.
- `layout-id 44` detects headphones but gives no sound.
- Adding EAPD and amp-unmute verbs for `0x21 -> 0x02` was injected at runtime but still gave no headphone audio.
- `layout-id 66` was reported to make headphones work while speakers fail, and its platform has a `0x21 -> 0x03` headphone path.

Custom layout:

- `Resources/ALC294/layout533.xml`
- `Resources/ALC294/Platforms533.xml`
- `Resources/PinConfigs.kext/Contents/Info.plist`

Expected test boot argument:

```bash
alcid=533
```

Build requirements:

- Full Xcode, not only Command Line Tools
- MacKernelSDK
- Lilu bootstrap, as used by upstream AppleALC GitHub Actions

Local build command after dependencies are ready:

```bash
xcodebuild -jobs 1 -configuration Release -arch ACID32 -arch x86_64
```

This machine currently cannot build because `xcodebuild` points to Command Line Tools:

```text
xcode-select: error: tool 'xcodebuild' requires Xcode, but active developer directory '/Library/Developer/CommandLineTools' is a command line tools instance
```
