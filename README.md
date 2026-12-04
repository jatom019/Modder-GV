# Spotify Client Patcher (Rust)

A lightweight, standalone Windows patcher and modder for the desktop Spotify client, written in Rust. It injects custom CSS and JavaScript directly into the Spotify UI (`xpui.spa`), enabling custom themes, UI tweaks, and ad-banner removal without external runtime dependencies.

## Features

* **Built-in Theme Switcher:** Switch themes directly from the Spotify interface with persistent settings saved in `localStorage`.
  * **Cherry** – Dark UI with cherry-pink accents.
  * **Ice** – Cool blue tones and frosted glass highlights.
  * **Poland** – Clean white and red color scheme.
  * **Nord-Dark** – Muted Arctic palette inspired by Nord.
  * **Anime** – Anime-inspired styling with customizable CSS background variables.
  * **Hentai (18+ / NSFW)** – Optional adult theme with a dedicated toggle/confirmation in the UI and custom CSS background support.
  * **Glitch-Violet** – Dark cyberpunk/violet accent theme.
* **Custom Download Button:** Adds a modular download button hook to the player/navigation bar for metadata or custom extensions.
* **Ad-Banner Removal:** Cleans up and hides promotional/ad slots in the web-based UI layer.
* **Safe Backup & Restore:** Automatically creates a backup (`xpui.spa.bak`) before patching, terminates running `Spotify.exe` processes safely, and allows one-click restoration to the stock client.
* **Single Executable:** Compiles into a fast, standalone `.exe` with zero external dependencies.

## Getting Started

### Prerequisites

* Windows OS with the standard desktop version of Spotify installed (`%APPDATA%\Spotify\Apps\xpui.spa`)
* [Rust & Cargo](https://rustup.rs/) (if building from source)

### Building from Source

1. Clone the repository:
`git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git && cd YOUR_REPOSITORY`
2. Build the release binary:
`cargo build --release`
3. Run the executable located at `target/release/<project-name>.exe`.

## Usage

1. Run the patcher executable.
2. Choose the **Patch / Install** option (the tool will automatically close Spotify, back up `xpui.spa`, inject the custom styles/scripts, and repack the archive).
3. Launch Spotify and use the new **Themes** button in the top/navigation bar to switch styles on the fly.
4. To revert all changes, run the patcher and select **Restore Backup** (note: official Spotify updates may overwrite `xpui.spa`, requiring you to re-run the patcher).

## Disclaimer

This project is an educational experiment focused on UI customization and `.spa` archive patching. It does not include any proprietary Spotify assets, copyrighted media, or DRM-bypass mechanisms. Use at your own discretion.

## License

Distributed under the MIT License. See `LICENSE` for more information.
