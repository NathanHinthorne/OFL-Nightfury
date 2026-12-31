# Nightfury

> A Nordic rune inspired font with an imperfect, hand-drawn style.

[![Build](https://github.com/NathanHinthorne/OFL-Nightfury/actions/workflows/build.yaml/badge.svg)](https://github.com/NathanHinthorne/OFL-Nightfury/actions/workflows/build.yaml)

Nightfury brings a rough, hand-drawn character to rune-inspired lettering. The
current release contains one static Regular style.

## Download

Download a published font bundle from [GitHub Releases](https://github.com/NathanHinthorne/OFL-Nightfury/releases).
You can also find the latest build files in the
[Actions tab](https://github.com/NathanHinthorne/OFL-Nightfury/actions): open a
successful workflow run and download its font artifact.

## Building

The font source is the UFO in [`sources/Nightfury.ufo`](./sources/Nightfury.ufo/).
The project is configured to build static TrueType (`.ttf`) and WOFF2 (`.woff2`)
files.

To build locally, run:

```sh
make build
```

Generated font files are placed in `fonts/`. The project also provides:

- `make test` to run font quality checks with Fontspector.
- `make proof` to generate HTML proofs.

GitHub Actions builds and tests the project automatically. Pushing a version tag
also triggers a release bundle; for example:

```sh
git tag 1.0.0
git push origin 1.0.0
```

## About

Nightfury is designed by Nathan Hinthorne. This repository uses the Google Fonts
Project Template build workflow; that does not imply that Nightfury is currently
published or approved for distribution by Google Fonts.

## License

Nightfury is licensed under the SIL Open Font License, Version 1.1. See
[`OFL.txt`](./OFL.txt) for the license text and
[openfontlicense.org](https://openfontlicense.org) for the FAQ.

## Contributing

Bug reports and contributions are welcome. Please open an
[issue](https://github.com/NathanHinthorne/OFL-Nightfury/issues) or submit a
pull request.
