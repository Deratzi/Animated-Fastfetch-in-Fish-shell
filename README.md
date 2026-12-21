# Animated-Fastfetch-in-Fish-shell
How to make Fastfetch animated in Fish shell
<div align="center">

# Animated Fastfetch in Fish Shell

How to make Fastfetch animated in Fish shell

![Shell](https://img.shields.io/badge/Shell-Fish-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Terminal](https://img.shields.io/badge/Terminal-Kitty-000000?style=for-the-badge)
![Tool](https://img.shields.io/badge/Tool-Fastfetch-blue?style=for-the-badge)
![Dependency](https://img.shields.io/badge/ImageMagick-Required-orange?style=for-the-badge)

<video src="https://github.com/user-attachments/assets/3edb236d-77cd-4219-8ef8-a4760ad9ce31" controls="controls" style="max-width: 100%;"></video>

https://github.com/user-attachments/assets/3edb236d-77cd-4219-8ef8-a4760ad9ce31

## Dependencies

- **Fish shell**
- **Kitty terminal** (uses `kitten icat`)
- **Fastfetch**
- **ImageMagick** (`magick` handles the aspect-ratio calculation)

## Setup

First, they should check which GIF is currently in use:

```fish
grep 'set -l gif' ~/.config/fish/functions/ffgif.fish
