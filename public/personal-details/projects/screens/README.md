# Screens

A Windows desktop app that replaces the look of the standard taskbar with switchable styles, and fills the empty desktop with living wallpapers, app shelves and small pets.

Source: [github.com/AadityaH24/Screens](https://github.com/AadityaH24/Screens)
Download: [latest release](https://github.com/AadityaH24/Screens/releases/latest)

> **Status: early build (v0.5).** It is unsigned and has not been confirmed on a physical PC yet, so expect rough edges.

![The Glass Island preset: a floating pill bar, a glass clock wallpaper, three app shelves and two pets](public/personal-details/projects/screens/images/glass-island.jpg)

## What it does

- **Styles**: 7 layouts, including Island, Notch and Orbit, combine with 15 skins. There are 15 ready-made presets, and you can save your own mixes
- **Living wallpapers**: 16 moving scenes, each with a matching clock
- **App shelves**: Games, Work and Recent sit on the desktop in 5 designs
- **Desktop pets**: 11 interactive companions

![The Night City preset: a neon dock and bar over a synthwave wallpaper](public/personal-details/projects/screens/images/night-city.jpg)

![The Quiet Notch preset: a minimal notch hanging from the top edge of the screen](public/personal-details/projects/screens/images/quiet-notch.jpg)

![The 11 desktop pets: Byte, Jelly, Volt, Wisp, Bubbles, Mochi, Quack, Fold, Tock, Tilde and Floppy](public/personal-details/projects/screens/images/pets.jpg)

*Pictures are from the app's built-in preview, with sample apps and files.*

## Stack

- **Tauri 2 (Rust)** for the desktop app and its Windows integration
- **HTML, CSS and JavaScript** for the interface
- **WebGL** for the living wallpapers

## How it is built

```
ui/  (HTML, CSS, JavaScript)
   │   bars, shelves, pets, WebGL wallpapers
   ▼
Tauri 2
   │
   ▼
src-tauri/  (Rust)
       Windows calls, shelf contents, shortcuts, tray icon
```

Every style is data. A preset is one line that names a layout, a skin, a shelf design and a pet, so new looks can be added without touching the rest of the app.

## License

Free and open source under the GNU GPL v3.
