<p align="center">
  <img src="docs/icon.png" width="140" alt="Moofy">
</p>

<h1 align="center">Moofy</h1>

<p align="center"><b>English</b> · <a href="README.zh-CN.md">中文</a></p>

<p align="center">
  A cream-white, fluffy Highland cow that lives on your desktop 🐮<br>
  She tidies your desktop, and goes fishing with you.
</p>

<p align="center">
  <img alt="Ubuntu" src="https://img.shields.io/badge/Ubuntu-supported-E95420?logo=ubuntu&logoColor=white">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-supported-0078D6?logo=windows&logoColor=white">
  <img alt="license" src="https://img.shields.io/badge/license-freeware-green">
</p>

![Moofy's meadow and lake](docs/screenshot.en.png)

## ✨ Features

### 🐮 Moofy herself

<img src="docs/demo-interact.en.gif" alt="Petting, dragging, then walking back to the meadow" width="100%">

- Long, smooth cream fur, short fabric horns and a tartan bow. She blinks, and her eyes follow your mouse.
- Moves smoothly. Drag her anywhere on the screen and she stays where you drop her.
- Click her for a happy little heart. Right-click for a menu: feed her, send her to bed, let her roam, turn "Start at sign-in" on or off, release some fish, empty the pond, switch language, rename her, or close Moofy.
- Give her any name you like (up to 10 letters). The barn and meadow signs change with it, and she remembers it next time.

  <img src="docs/demo-rename.en.gif" alt="Rename from the right-click menu and the barn and meadow signs change too" width="100%">

### 🏡 The barn and the meadow
- A red barn in the bottom-left corner, with animations for going in and out, and Zzz's while she sleeps.
- A wooden fence encloses her meadow. Its gate stays closed and only opens when Moofy walks through, then swings shut behind her.
- Two large ponds and two smaller ones, joined by narrow streams with wooden arched bridges. A spring, willows, a pine, shade trees, reeds, water lilies and a stone lantern dress the banks.
- Moofy walks around the water and takes the bridges to cross it. She comes and goes along the bottom, through the barn door, never over the roof.

### 🧹 Desktop tidying

<img src="docs/demo-tidy.en.gif" alt="A new file appears and Moofy pushes it to the top row" width="100%">

- When a new file or folder shows up on your desktop, Moofy leaves the meadow and nudges the icons with her horns into neat rows along the top of the screen.
- Icons are sorted by type: shortcuts first, then folders, then files, with files of the same kind (Word, spreadsheets, slides, PDFs, pictures…) side by side.
- When you switch from two monitors to one, any file that lands inside the fence, or on a screen that no longer exists, is moved to a free spot outside the fence.
- **She only moves icons. She never deletes files or puts them in the trash.**
- Icons that land inside the fence or in the lake are moved out right away. If there are too many icons for the free space, the rest stay by the lake and meadow, and she tells you.
- Want her to leave your desktop alone? Right-click and turn **Desktop tidying** off. "Tidy the desktop" is greyed out, and she leaves every icon where it is, even new files or ones lying on the meadow or lake. Turn it back on any time.

### 🎣 Fishing and fish-keeping

<img src="docs/demo-fishing.en.gif" alt="Cast, strike, the fish flies into the pond, then open the fish guide" width="100%">

- There is a big lake with a little island in the bottom-right corner. Click the water to cast. The float lands and settles with two marks above the water.
- When the float bobs, click again **within 1 second** to strike. You have a 30% chance of a catch.
- A caught fish is flung through the air into the ponds in Moofy's meadow, where it swims under the see-through water and follows the streams to visit the other ponds.
- 7 kinds of fish, each with its own size and weight: bitterling, crucian carp, goldfish, perch, grass carp, common carp, and the rare koi. Moofy reports weights in kilograms.
- Or right-click and ask Moofy to **go fishing for you**. She walks to the lake, casts and strikes by herself, and comes home after up to 20 fish (or 80 casts), or when the ponds are full. To call her back early, right-click and choose "Stop fishing".

  <img src="docs/demo-helper.en.gif" alt="Moofy is asked to go fishing, walks to the lake, catches one and walks home" width="100%">

- There's a fish guide on a stand by the lake. Click it to see every kind of fish and how rare it is.

  <img src="docs/guide.en.png" alt="The fish guide" width="60%">

- To **set fish free**, right-click and choose "Release some fish…", then pick up to 5. Moofy scoops them out with a landing net, walks to the lake and lets them go.

  <img src="docs/demo-release.en.gif" alt="Two fish are picked, scooped out with a net, carried to the lake and released" width="100%">

- The ponds hold up to 60 fish. Catch another when they are full and Moofy nets the lightest fish and carries it back to the lake; a catch lighter than all of them goes straight back in. Your fish are saved and survive restarts.

## 🖥️ Screens

The barn, meadow, pond and lake scale together with your main screen, so the scene looks the same at any resolution or display scale.

## 🌐 Language

Moofy follows your system language: Chinese if your system is in Chinese (weights in jin), English otherwise (weights in kg).
You can also switch any time from the right-click menu, and your choice is remembered.

## 💻 Supported systems

| System | Status |
|---|---|
| Ubuntu 22.04 (GNOME desktop, X11 session) | ✅ Supported |
| Windows 10 / 11 (64-bit) | ✅ Supported |
| macOS | Not supported for now |

## 📦 Install

### Ubuntu 22.04 (GNOME desktop, X11 session)

Download `moofy_<version>_amd64.deb` from [Releases](https://github.com/yl2119/snugglings/releases/latest), then run this in your downloads folder:

```bash
sudo apt install ./moofy_*_amd64.deb
```

Find **Moofy** in your app list. From then on she starts automatically when you log in (to stop that, right-click her and turn off "Start at sign-in"). To uninstall:

```bash
sudo apt remove moofy
```

Your fish are saved in `~/.local/share/desktop-pet/pond.json` and survive uninstalls and upgrades.

### Windows

Download `moofy_<version>_x64-setup.exe` from [Releases](https://github.com/yl2119/snugglings/releases/latest) and double-click it. No administrator rights needed.

The installer isn't code-signed yet, so Windows SmartScreen may warn you: choose **More info → Run anyway**.

Find "Moofy" in the Start menu. She starts automatically when you sign in (you can untick this during setup, or right-click her later and turn off "Start at sign-in"). To uninstall, go to Settings → Apps → Installed apps.

Tidying needs the desktop's "Auto arrange icons" option off, so Moofy turns it off the first time she tidies.

Your fish are saved in `%APPDATA%\Moofy\pond.json` and are kept when you uninstall or upgrade.

## 📄 License

Free to use, all rights reserved. See [LICENSE](../LICENSE).
