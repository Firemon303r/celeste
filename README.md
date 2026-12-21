# Celeste - unofficial web port files

Files for the unofficial web port of Celeste (2018). The game data pack
is built from game files the owner unpacked locally. The loader
`index.html` downloads the pack and starts the game.

Files:
- `data/index.json`: file table of the data pack.
- `data/game00..NN`: game data pack (Content folder), raw, 14 MB parts.
- `_framework/`: .NET WebAssembly runtime. `dotnet.native.wasm` is split
  into parts (`dotnet.native.wasm00..07` + `.count`) because it is 101 MB.
- `bundle.js`, `styles.css`: web port frontend.
- `assets/`: loading screen art from the game, port icon and logo.
- `index.html`: loader page (also works on GitHub Pages).

The first load downloads the pack and saves it in the browser IndexedDB
cache. A Chromium browser is recommended; about 2 GB of memory is needed.

Unofficial port by ProxyKit. Celeste is a trademark of Extremely OK Games, Ltd.
Engine runtime: Mercury Workshop celeste-wasm web port (v0.9 legacy single-threaded):
https://github.com/MercuryWorkshop/celeste-wasm
