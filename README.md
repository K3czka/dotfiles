Aaa, rozumiem — chcesz, żeby README było normalnie sformatowane na GitHubie: duże nagłówki, listy, osobne sekcje i bloki kodu, a nie wszystko zlane w jeden tekst.

Wklej poniższą wersję bezpośrednio do `README.md`:

Pisanie

# k3czka's dotfiles

My personal Linux setup. Here you can find my configs, themes, scripts and other customizations.

I use CachyOS with KDE Plasma. I like keeping my desktop clean, simple and looking good.

This repository contains the settings and tools I use every day. I also add new things and make changes whenever I feel like improving my setup.

---

# Preview

_Screenshots coming soon\!_

---

# My Setup

## System & Desktop

- CachyOS
- KDE Plasma
- KWin

## Terminal & Shell

- Kitty
- Fish
- Starship
- Fastfetch
- Tmux

## Development

- Neovim
- Visual Studio Code / VSCodium
- Git

## Themes & Appearance

- Catppuccin Lavender
- Rose Pine Moon
- KDE themes and colors
- Custom fonts and icons
- Wallpapers

---

# Repository Structure

text

```text
.
├── dot_config/
│   ├── fish/
│   ├── kitty/
│   ├── fastfetch/
│   ├── nvim/
│   ├── starship.toml
│   └── ...
├── scripts/
├── assets/
└── README.md
```

The repository will change as I add more configs and tools.

---

# Installation

I use [chezmoi](<https://www.chezmoi.io/>) to manage my dotfiles.

## Requirements

- Git
- chezmoi
- CachyOS or another Arch-based Linux distribution

Some configs may need extra programs to work properly.

## Quick Install

**Warning:** These configs may replace your current settings. Make a backup before installing\!

Install chezmoi:

bash

```bash
sudo pacman -S chezmoi git
```

Download my dotfiles:

bash

```bash
chezmoi init YOUR_GITHUB_USERNAME
```

Check what will change:

bash

```bash
chezmoi diff
```

Apply the configs:

bash

```bash
chezmoi apply
```

## Manual Install

You can also install only the configs you want:

bash

```bash
chezmoi apply ~/.config/fish
chezmoi apply ~/.config/kitty
chezmoi apply ~/.config/fastfetch
```

---

# Updating

Get the latest changes:

bash

```bash
chezmoi update
```

Check changes before applying:

bash

```bash
chezmoi diff
```

---

# Disclaimer

These dotfiles are made for my own computer and may not work perfectly on every Linux system.

Some settings may need extra programs or manual changes.

Always check the configs before installing them on your computer.

---

# Credits

Some themes, icons and configs come from other Linux projects and their creators.

Thanks to everyone who shares their work with the Linux community\!

---

\<p align="center"\> \<i\>Made with Linux and a lot of customization. 🐧\</i\> \</p\>

Ważne: GitHub wyświetli nagłówki jako duże tytuły, listy jako wypunktowania, a komendy w osobnych okienkach. Nie usuwaj znaków `#`, `-` ani potrójnych backticków — odpowiadają za formatowanie.
