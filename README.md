# Animated-Fastfetch-in-Fish-shell
How to make Fastfetch animated in Fish shell
<div align="center">

# Animated Fastfetch in Fish Shell

How to make Fastfetch animated in Fish shell

![Shell](https://img.shields.io/badge/Shell-Fish-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Terminal](https://img.shields.io/badge/Terminal-Kitty-000000?style=for-the-badge)
![Tool](https://img.shields.io/badge/Tool-Fastfetch-blue?style=for-the-badge)
![Dependency](https://img.shields.io/badge/ImageMagick-Required-orange?style=for-the-badge)

</div>
https://github.com/user-attachments/assets/5a67de87-f33b-48d8-9126-014f662b2fa0

## Dependencies

- **Fish shell**
- **Kitty terminal** (uses `kitten icat`)
- **Fastfetch**
- **ImageMagick** (`magick` handles the aspect-ratio calculation)

## Setup

First, they should check which GIF is currently in use:

```fish
grep 'set -l gif' ~/.config/fish/functions/ffgif.fish
