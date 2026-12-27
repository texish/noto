# Noto

Noto is Google's collection of typefaces for the scripts of the world. Here are the serif and the sans-serif for Latin, Greek and Cyrillic, by Monotype for Google, the pictorial symbols, chess pieces among them, and the emoji as outlines of one colour.

Scripts: Latin, Greek, Cyrillic, and Devanagari in the sans-serif; symbols; emoji.

| Folder | Styles | Version | In texish |
|---|---|---|---|
| `fonts/NotoSerif` | Regular, Italic, Bold, Bold Italic | 1.03 | `noto` |
| `fonts/NotoSans` | Thin, ExtraLight, Light, Regular, Medium, SemiBold, Bold, ExtraBold, Black, each upright and italic | 2.007 | `noto`, its sans style |
| `fonts/NotoSansSymbols2` | Regular | 2.008 | `chess` |
| `fonts/NotoEmoji` | Regular | 3.002 | `emoji` |

## Where it is from

The files are from Google Fonts. Those of [Noto Sans Symbols 2](https://fonts.google.com/specimen/Noto+Sans+Symbols+2) and [Noto Emoji](https://fonts.google.com/specimen/Noto+Emoji) are the ones in [google/fonts](https://github.com/google/fonts/tree/main/ofl); those of Noto Serif and Noto Sans are, as far as can be told, an earlier build of its, of older versions than it has today.

Nothing is changed in them for texish. They are collected here for [texish](https://github.com/texish/texish).

## In texish

    {\typeface{noto} …}

It comes with texish.

## License

Noto is under the SIL Open Font License 1.1. The text is in `LICENSE`, and beside the fonts in each folder.

> Copyright 2012 Google Inc. All Rights Reserved.

> Copyright 2015-2021 Google LLC. All Rights Reserved.

> Copyright 2022 The Noto Project Authors (https://github.com/notofonts/symbols)

> Copyright 2013 Google LLC

The files of Noto Serif 1.03 say of themselves that they are under the Apache License 2.0. Google, whose copyright it is, has since put that version under the SIL Open Font License ([google/fonts, January 2016](https://github.com/google/fonts/commit/fc385153)). Both allow what is done here, and both texts are in this repository, the older one as `LICENSE-APACHE.txt`.
