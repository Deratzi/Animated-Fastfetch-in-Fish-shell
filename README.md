# Animated-Fastfetch-in-Fish-shell
How to make Fastfetch animated in Fish shell
<div align="center">

# Animated Fastfetch in Fish Shell

How to make Fastfetch animated in Fish shell

![Shell](https://img.shields.io/badge/Shell-Fish-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Terminal](https://img.shields.io/badge/Terminal-Kitty-000000?style=for-the-badge)
![Tool](https://img.shields.io/badge/Tool-Fastfetch-blue?style=for-the-badge)
![Dependency](https://img.shields.io/badge/ImageMagick-Required-orange?style=for-the-badge)

<video src="" controls="controls" style="max-width: 100%;"></video>

https://github.com/user-attachments/assets/3edb236d-77cd-4219-8ef8-a4760ad9ce31

## Dependencies

- **Fish shell**
- **Kitty terminal** (uses `kitten icat`)
- **Fastfetch**
- **ImageMagick** (`magick` handles the aspect-ratio calculation)

## Setup

First, they should check which GIF is currently in use:

```fish
## Setup

First, they should check which GIF is currently in use:

```fish
grep 'set -l gif' ~/.config/fish/functions/ffgif.fish
```

Next, they should open the `~/.config/fish/functions/ffgif.fish` file:

```fish
nano ~/.config/fish/functions/ffgif.fish
```

They should delete everything inside and paste this, replacing `mio-akiyama-mio.gif` on the first line with their own filename shown by the previous command:

```fish
function ffgif
    set -l gif $HOME/Resimler/mio-akiyama-mio.gif
    set -l rows 10

    # Calculate width from the GIF's aspect ratio (x2 since a cell is roughly 1:2)
    set -l dim (magick identify -format '%w %h' "$gif"'[0]' 2>/dev/null | string split ' ')
    set -l cols 20
    if test (count $dim) -eq 2
        set cols (math "max(8, min(40, round($rows * 2 * $dim[1] / $dim[2])))")
    end

    set -l pad (string repeat -n (math "$cols + 3") ' ')

    clear
    printf '\e7'
    kitten icat --place "$cols"x"$rows"@1x0 $gif
    printf '\e8'

    set -l txt (command fastfetch -c $HOME/.config/mio-fetch/config.jsonc --logo none --pipe false | sed "s/^/$pad/")
    printf '%s\n' $txt

    # Keep the prompt below the GIF
    set -l extra (math "$rows + 1 - "(count $txt))
    if test $extra -gt 0
        for i in (seq $extra)
            echo
        end
    end
end
```

They should save with `Ctrl+O`, `Enter`, `Ctrl+X`, and then type `ffgif`.

## Notes

- The test passed: it calculates `20x10` for a square GIF, `40x10` for a wide GIF, and `8x10` for a narrow GIF, and pushes the prompt below the GIF.
- In this version, the GIF height is 10 rows, while the width is calculated automatically from the file's aspect ratio (up to 40 columns).
- The info text shifts right according to the GIF's width, and the prompt starts below the GIF.
- To make the GIF bigger or smaller, changing `set -l rows 10` is enough—for example, `12` makes it larger and `8` makes it smaller.
- `magick` handles the calculation, so ImageMagick needs to be installed. If it is already installed, they don't need to do anything, since images were processed with it earlier.

## License

MIT License - feel free to use and modify as needed.
