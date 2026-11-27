# 📸 Gallery for M5Stack Cardputer ADV

![Version](https://img.shields.io/badge/Version-5.0-brightgreen?style=flat-square)
![Device](https://img.shields.io/badge/Device-M5Stack_Cardputer_ADV-orange?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-ESP32--S3-blue?style=flat-square)
![Formats](https://img.shields.io/badge/Formats-GIF%20%7C%20JPG%20%7C%20PNG%20%7C%20BMP-purple?style=flat-square)

Turn your **M5Stack Cardputer ADV** into a smooth, feature-rich pocket gallery and animated desk display.

---

## 📺 Demo

![Project Demo](compressGIF.gif)

---

## ✨ What's New in V5.0

* **Flicker-Free GIF Engine:** Double-buffered sprite rendering (`M5Canvas`) eliminates HUD blinking and artifacts, with automatic centering for images and GIFs smaller than `240×135`.
* **Playback & Frame Control:** Pause or resume GIF animations anytime with `G0`, and step forward frame-by-frame (`>`) while paused.
* **File Manipulation Menu (`Tab`):**
  * **Delete (`d`):** Remove files directly from the SD card with a confirmation prompt (`y/n`).
  * **Rename (`r`):** Edit filenames on-device while automatically preserving the original file extension.
  * **Startup Favorite (`s`):** Pin any image or GIF to launch automatically on boot (marked with a ❤️ icon on the HUD).
  * **Slideshow Mode (`a`):** Hands-free playback in sequential (`ORDER`) or `RANDOM` mode for both static photos and looped GIFs.
  * **Tactile Audio Feedback (`v`):** 5 volume levels (`0%` – `100%`) with crisp click feedback.
* **Clean Screen Mode (`h`):** Hides battery, counter, and overlays for a clean desk-widget look.
* **Smart Persistence & Battery Care:** Saves brightness, volume, and startup favorite across reboots, and automatically dims the screen when battery drops below `10%`.
* **Scrollable Menus:** Circular scrolling for folders (`'`) and paginated on-screen key help (`i`).

---

## 🚀 How to Use

### 1. Prepare your SD Card
Create a root folder named `Pictures` and organize your files inside album subfolders (do not place files directly in `/Pictures`):

```text
SD Card Root
└── 📁 Pictures
    ├── 📁 Anime_GIFs
    │   ├── scene1.gif
    │   └── night_train.gif
    └── 📁 Wallpapers
        ├── car.jpg
        └── cyber.png
```

![Folder Structure](пикчур.jpg)

* **Supported Formats:** `.gif`, `.jpg` / `.jpeg`, `.png`, `.bmp`
* **Recommended Resolution:** `240 × 135 px` (16:9) for full-screen playback without borders. Smaller files are centered automatically.
* **Sample Packs:** Ready-to-use `240×135` image and GIF archives (`Picture.zip`, `gifs.zip`) are available in the **[Releases](../../releases)** section.

### 2. Launch the App
1. Insert the microSD card into your Cardputer ADV.
2. Launch **Gallery** — it automatically opens your pinned startup favorite or the first available album.
3. Press `'` to switch between folders at any time.

---

## ⌨️ Controls

### Main Viewer
| Key | Action |
| :--- | :--- |
| `,` / `/` (`<` `>`) | Previous / Next file |
| `[` / `]` | Skip 10 files backward / forward |
| `;` / `.` (`^` `v`) | Increase / Decrease display brightness |
| `G0` (`BtnA`) | Pause / Resume GIF playback |
| `/` (`>`) *(while paused)* | Step GIF forward by 1 frame |
| `h` | Toggle Clean Screen (Hide HUD) |
| `Tab` | Open **File Menu** |
| `'` | Open **Folder Selection** menu |
| `l` | Show **File Info** (name, size, format, path) |
| `i` | Open scrollable **Key Info** help |
| `` ` `` or `Esc` | Close active menu / return to viewer |

### File Menu (`Tab`)
| Key | Action |
| :--- | :--- |
| `d` | Delete current file (`y` to confirm, `n` to cancel) |
| `r` | Rename current file (`Enter` to save, `Esc` to cancel) |
| `s` | Set current file as startup favorite |
| `a` | Cycle Slideshow mode (`OFF` → `ORDER` → `RANDOM`) |
| `v` | Cycle UI sound volume (`0%` → `25%` → `50%` → `75%` → `100%`) |

---

## 🛠 Installation

1. Download the latest `.bin` firmware from the **[Releases](../../releases)** page.
2. Flash it via **M5Burner** or **M5Launcher (OTA)**:
   * **Search:** `Gallery`
   * **Author:** `@Frontendency`

---

## 👨‍💻 Contacts

* **Telegram:** [@CardpadADV](https://t.me/CardpadADV)
* **GitHub:** [@FronTendency](https://github.com/FronTendency)

---

## ☕ Donations

If you enjoy using this app and would like to support future updates, donations are never expected, but always appreciated!

### Bank Cards
* **Euro (€):** `5471 2800 3074 6553`
* **Dollar ($):** `4454 3000 0486 3970`

### Crypto
* **USDT (TRC20):** `THBaWZtzXBFLypmjoxtERXgVpLJ5fBnbZm`  
  [Send via Trust Wallet](https://link.trustwallet.com/send?coin=195&address=THBaWZtzXBFLypmjoxtERXgVpLJ5fBnbZm&token_id=TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t)
* **USDT (ERC20):** `0x1B03AC4310401e7A3026b1539282A4d8F2aeEa87`  
  [Send via Trust Wallet](https://link.trustwallet.com/send?coin=60&address=0x1B03AC4310401e7A3026b1539282A4d8F2aeEa87&token_id=0xdAC17F958D2ee523a2206206994597C13D831ec7)
