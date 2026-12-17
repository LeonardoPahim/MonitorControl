# Monitor Control

Lightweight Windows utility to control monitor brightness, contrast, input source, and color settings directly over DDC/CI—no external hardware or on-screen menus required.

<p align="center">
  <img src="docs/how-it-works.gif" alt="How Monitor Control works: WinForms sliders send DDC/CI VCP commands via dxva2.dll over HDMI or DisplayPort directly to the monitor" width="860" />
</p>

### App Screenshot

<img src="docs/screenshot.png" alt="Monitor Control screenshot" width="400">

## Features

- Adjust brightness and contrast
- Switch input source (HDMI, DisplayPort, USB-C, etc.)
- Change color presets, picture modes, and RGB gain levels
- Multi-monitor support

## Tech Stack

- **C# / Windows Forms** (.NET Framework 4)
- **DDC/CI** via the native Windows Monitor Configuration API (`dxva2.dll`)
- Zero external IDE dependencies—builds with the built-in Windows C# compiler

## Build & Run

Run `build.bat` from the repository root to compile the executable using the C# compiler bundled with Windows, then launch the generated `.exe`.
