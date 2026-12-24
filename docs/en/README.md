<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# png

**Reads and writes PNG images**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Turns a PNG file in memory into pixels, and pixels into a file. It checks every part of a file, and refuses a damaged one with the reason.

## Features

- Every kind and depth of color: gray, true color, palette and transparency, from 1 to 16 bits
- Interlaced images
- The sum of every part and of the data is checked
- Writes samples of 8 bits, with transparency only when it is needed
- A limit on the size, so that a small file cannot ask for much memory

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add png
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `png.decoder` | `بي_إن_جي.مفكك` | From a file to pixels |
| `png.encoder` | `بي_إن_جي.مرمز` | From pixels to a file |
| `png.png_image` | `بي_إن_جي.صورة_بي_إن_جي` | The image, and the errors of a file |

## Notes

- Pixels are `0xAARRGGBB` with straight alpha, from the top row.
- A sample of 16 bits is read by its high byte.
- The package does not convert between color spaces.
- Of an animated image only the first picture is read.

## Dependencies

Installed automatically: [checksum](https://github.com/supax0/checksum), [compression](https://github.com/supax0/compression)

## License

[MIT](../../LICENSE)
