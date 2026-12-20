-----

<div align="center">
<img alt="Logo" height="50" src="https://raw.githubusercontent.com/berrnd/Traything/main/logo.svg?sanitize=true" />
<h2>A simple but practical (Windows) tray web browser, media / stream player and program launcher.</h2>
<em><h4>This is a hobby project by <a href="https://berrnd.de">Bernd Bestel</a></h4></em>
</div>

-----

## Features / Motivation

I wanted to have a simple tool which stays in the tray and let you define custom menu items to

- launch programs
- execute web requests (`GET` / `POST`)
- has a little web browser integrated (using [CefSharp](https://cefsharp.github.io))
- has a little media player integrated (using [LibVLCSharp](https://github.com/videolan/libvlcsharp))
- is a portable application, to have a kind of central configuration while also showing specific menu items only on certain machines

to have some things at hand right from the tray - I haven't found that, so this is Traything.

I personally use this to conveniently control my smart home and many more things.

## Questions / Help / Bug Reports / Feature Requests

Please use the [Issue Tracker](https://github.com/berrnd/Traything/issues/new/choose) for any requests.

## How to Install

Traything is a portable application, just unpack the [latest release](https://github.com/berrnd/Traything/releases/latest) and launch `Traything.exe`.

## How to Update

Just overwrite everything with the [latest release](https://github.com/berrnd/Traything/releases/latest) while keeping `Traything.xml` (in this file any configuration is stored).

## Contributing / Say Thanks

See [https://berrnd.de/say-thanks](https://berrnd.de/say-thanks?project=Traything) if you just want to say thanks or [Contributing](https://github.com/berrnd/Traything?tab=contributing-ov-file#contributing-ov-file) for anything else.

## Roadmap

There is none. The progress of a specific bug/enhancement is always tracked in the corresponding issue, at least by commit comment references.

## Screenshots

![tray-menu](https://github.com/berrnd/Traything/raw/main/.github/publication_assets/tray-menu.png "tray-menu")

![main-window](https://github.com/berrnd/Traything/raw/main/.github/publication_assets/main-window.png "main-window")

![edit-item](https://github.com/berrnd/Traything/raw/main/.github/publication_assets/edit-item.png "edit-item")

https://github.com/user-attachments/assets/f2aa9f53-5bfa-4991-a1e2-42bb5e25f0c0

## How to build

You will need Visual Studio 2026. All dependencies are included or available via NuGet.

## License

The MIT License (MIT)
