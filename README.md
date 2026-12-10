k3czka's dotfiles

<p align="center">
<img src="https://img.shields.io/badge/OS-CachyOS-1793D1?style=for-the-badge&logo=linux&logoColor=white" />
<img src="https://img.shields.io/badge/Desktop-KDE%20Plasma-1D99F3?style=for-the-badge&logo=kde&logoColor=white" />
<img src="https://img.shields.io/badge/Shell-Fish-4AAE47?style=for-the-badge&logo=fishshell&logoColor=white" />
<img src="https://img.shields.io/badge/Manager-chezmoi-6C63FF?style=for-the-badge" />
</p>

My personal Linux setup. Here you can find my configs, themes, scripts and other customizations.

I use CachyOS with KDE Plasma. I like keeping my desktop clean, simple and looking good.

This repository contains the settings and tools I use every day. I also add new things and make changes whenever I feel like improving my setup.

Preview

Screenshots coming soon!

My setup
System & Desktop
CachyOS
KDE Plasma
KWin
Terminal & Shell
Kitty
Fish
Starship
Fastfetch
Tmux
Development
Neovim
Visual Studio Code / VSCodium
Git
Themes & Appearance
Catppuccin Lavender
Rose Pine Moon
KDE themes and colors
Custom fonts and icons
Wallpapers
Repository structure
text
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


The repository will change as I add more configs and tools.

Installation

I use chezmoi to manage my dotfiles.

Requirements
Git
chezmoi
CachyOS or another Arch-based Linux distribution

Some configs may need extra programs to work properly.

Quick install

Warning: These configs may replace your current settings. Make a backup before installing!

Install chezmoi:

bash
sudo pacman -S chezmoi git


Download my dotfiles:

bash
chezmoi init YOUR_GITHUB_USERNAME


Check what will change:

bash
chezmoi diff


Apply the configs:

bash
chezmoi apply

Manual install

You can also install only the configs you want:

bash
chezmoi apply ~/.config/fish
chezmoi apply ~/.config/kitty
chezmoi apply ~/.config/fastfetch

Updating

Get the latest changes:

bash
chezmoi update


Check changes before applying:

bash
chezmoi diff

Disclaimer

These dotfiles are made for my own computer and may not work perfectly on every Linux system

Some settings may need extra programs or manual changes

Always check the configs before installing them on your computer

Credits

Some themes, icons and configs come from other Linux projects and their creators

Thanks to everyone who shares their work with the Linux community

Made with Linux and a lot of customization
