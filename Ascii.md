# `ascii` tool
The `ascii` tool allows you to generate ASCII art from text or images. First we'll explain the modes this tool can be in.

<br>**Tip:** You can use >> to pipe the output of this tool into a file. For example:
```bat
ascii text "Ascii Sample!" >> myAsciiText.txt
```

## `text`
```cmd
ascii text <TEXT> [options]
```
This mode generates **FIGlet** text. An example output may look like this:
```
     _                   _   _     ____                                _          _
    / \     ___    ___  (_) (_)   / ___|    __ _   _ __ ___    _ __   | |   ___  | |
   / _ \   / __|  / __| | | | |   \___ \   / _` | | '_ ` _ \  | '_ \  | |  / _ \ | |
  / ___ \  \__ \ | (__  | | | |    ___) | | (_| | | | | | | | | |_) | | | |  __/ |_|
 /_/   \_\ |___/  \___| |_| |_|   |____/   \__,_| |_| |_| |_| | .__/  |_|  \___| (_)
                                                              |_|
```
Or, with a custom font:
```
 ________      ________                     ________      ________       ________      ___      ___           ________  ___           ________
|\_____  \    |\   ___ \                   |\   __  \    |\   ____\     |\   ____\    |\  \    |\  \         |\  _____\|\  \         |\  _____\
\|____|\ /_   \ \  \_|\ \    ____________  \ \  \|\  \   \ \  \___|_    \ \  \___|    \ \  \   \ \  \        \ \  \__/ \ \  \        \ \  \__/
      \|\  \   \ \  \ \\ \  |\____________\ \ \   __  \   \ \_____  \    \ \  \        \ \  \   \ \  \        \ \   __\ \ \  \        \ \   __\
     __\_\  \   \ \  \_\\ \ \|____________|  \ \  \ \  \   \|____|\  \    \ \  \____    \ \  \   \ \  \  ___   \ \  \_|  \ \  \____    \ \  \_|
    |\_______\   \ \_______\                  \ \__\ \__\    ____\_\  \    \ \_______\   \ \__\   \ \__\|\__\   \ \__\    \ \_______\   \ \__\
    \|_______|    \|_______|                   \|__|\|__|   |\_________\    \|_______|    \|__|    \|__|\|__|    \|__|     \|_______|    \|__|
                                                            \|_________|
```
The `<TEXT>` argument specifies the text to render. We'll also list the options for this mode:

### Options
- `-c` (`--color`)<br>
Specifies the color to use for the text. This can be one of 3 formats:
```bat
REM RGB
ascii text "Ascii Sample!" -c 255,0,0
ascii text "Ascii Sample!" -c "255, 255, 0"

REM Hex
ascii text "Ascii Sample!" -c #FF0000
ascii text "Ascii Sample!" -c ff0000
ascii text "Ascii Sample!" -c F00

REM Named Color
ascii text "Ascii Sample!" -c red
ascii text "Ascii Sample!" -c MediumSpringGreen
ascii text "Ascii Sample!" -c mediumspringgreen
REM To list named colors:
ascii -l
```

- `-a` (`--align`)<br>
Aligns the text to the `left`, `right`, or `center`.

- `-p` (`--pad`)<br>
Specifies whether the right side should be padded.

- `-f` (`--font`)<br>
Specifies a FIGlet Font (`.flf`) file to use. Warning! Some `.flf` fonts may not render correctly due to incompatible hardblank characters. For sample fonts, you can go to the [figlet-fonts](https://github.com/xero/figlet-fonts/blob/master/Examples.md) repository.

## `art`
This mode converts an image to ASCII art.
```cmd
ascii art <PATH> [options]
```
The `<PATH>` argument specifies the path to the image to convert.
### Options
- `-s` (`--scale`)<br>
Specifies a scaling factor for the ASCII art. The default is 40.<br>
The final size of the image is calculated as: [scale] x ([originalHeight] * [scale] / [originalWidth] / 2)<br>
For example, a scale of 80 on a 16x16 image would mean:
```math
80 x (16 * 80 / 16 / 2) = 80 x 40
```
- `-c` (`--colormode`)<br>
Specifies the color mode to use. Can be either `SingleColor` or `FullColor`. The default is `SingleColor`. `FullColor` means that the image can be rendered with full RGB colors.

- `-sc` (`--singlecolor`)<br>
Specifies the single color to use when the color mode is set to `SingleColor`. The default is White. This follows the same format as the `-c` (`--color`) option on the [`text`](ascii#options) mode.