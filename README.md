# ByteBox

Minimalist 1990s retro code hosting and version control web app with a companion browser IDE.

## Live Demo

- Home: `https://tenuser10.github.io/ByteBox/`
- IDE: `https://tenuser10.github.io/ByteBox/ide.html`

## Features

- **Retro 90s Interface:** Flat beveled borders, monospace typography, classic blue title bar, and zero visual bloat.
- **Authentication:** Firebase Authentication (`bytebox-5340c`) supporting Google Sign-In and Guest (Anonymous) login.
- **Repository & File Management:** Create and delete repositories, add/view/edit files, track commit history, and restore previous snapshots.
- **ByteBox IDE (`ide.html`):** Multi-tab code editor with line numbers, live HTML/CSS preview, JavaScript console output runner, and basic structure/bracket inspection across languages.
- **Local Storage & Backup:** Stores repository and commit data in `localStorage["bytebox_db"]` with JSON export support.

## Project Structure

- `index.html` — ByteBox main code host interface
- `ide.html` — ByteBox IDE editor and preview workspace
- `ByteBox logo.svg` — Project logo

## Author

- **TenUser10**
