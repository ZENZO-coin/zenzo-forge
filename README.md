![ZENZO Forge desktop app](assets/zenzo-wallet-desktop-app-banner.png)

# ZENZO Forge: Mesh Network and Game Client for ZENZO

ZENZO Forge is an Electron desktop app for the ZENZO mesh network: game assets, crafting and transfers. The downloads below are the companion ZENZO desktop wallet.

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


## What this repository does
ZENZO Forge is the mesh network and game/asset client of the ZENZO ecosystem. It is a JavaScript desktop application built with Electron. Each running Forge instance joins a peer-to-peer mesh network, shares the data it holds and finds the other instances. On top of that network sit crafting and asset transfers, and those steps touch ZNZ, so the Forge works together with ZENZO Core. The application ships guides for three integration paths: a REST interface, smart contracts and Unity integration, so a game project can connect to the network without writing the mesh layer from scratch. The Forge also links to ZENZO Arcade, the marketplace side of the ecosystem, where items and game assets change hands. Its repository holds the interface, the networking and database modules, the games manager, the scripting helpers and the documentation. The project is published under the CC0 1.0 Universal license, so other builders can study, reuse and extend the code. The Forge is one of three ecosystem tools that sit around the wallet, together with ZENZO Arcade for the marketplace and znz-js for developers. Its `docs` folder holds the REST interface, smart contract and Unity integration guides, and the repository keeps the interface, networking, database, games manager and scripting modules in separate files, so a contributor can change one layer without touching the others.

## Who uses it
Game developers connect an existing Unity or JavaScript project to the Forge through the REST interface, the smart contract docs or the Unity integration guide. Item creators publish assets and crafting recipes, then move them between players and games over the mesh network. Players run the Forge app as their client for the games and marketplaces built on the network. Node operators and wallet holders use the Forge beside ZENZO Core, which signs and broadcasts the transfers that the Forge asks for. If you want to see the ecosystem from the wallet side first, read the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-forge-guide.md">ZENZO Forge guide</a> and the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-arcade-guide.md">ZENZO Arcade guide</a>. Builders who want the transaction layer itself can read the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-sdk-developer-guide.md">ZENZO SDK developer guide</a>. The Forge runs on Windows, macOS and Linux as an Electron app, and it expects the companion ZENZO Core wallet on the same computer for the signing step. Release v2.1.1 of ZENZO Core is the current release that supplies those signing and transfer tools.

## Setup
### Run the app as a user
1. Install and open ZENZO Core, the companion wallet, from the download block above.
2. Start the Forge app and follow the setup, either automated or manual.
3. Unlock ZENZO Core so the Forge can perform crafting and transfers.
4. Add the game client or items you work with and confirm that the Forge lists connected peers.

### Work on the code as a developer
1. Install Node.js and npm on your computer.
2. Get the repository onto your machine and open a terminal in its folder.
3. Install the dependencies with `npm i`.
4. Start the app with `npm start`.
5. Package a build for your own testing with electron-packager when you need a distribution file.

The Forge never needs recovery words or private keys. It asks the wallet to sign, and the wallet does the signing. If a step fails, check that ZENZO Core is unlocked, that the wallet is synced to the current block height and that the Forge lists at least one connected peer.

## Contents
| Path | Purpose |
| --- | --- |
| `gui` | Interface files for the Forge window |
| `lib/index.js` | Entry module for the library side of the app |
| `lib/net.js` | Mesh network connections and peer messaging |
| `lib/database.js` | Local storage for items, recipes and network data |
| `lib/games_manager.js` | Registry of game clients and their assets |
| `lib/script.js`, `lib/util.js`, `lib/params.js` | Scripting helpers, utilities and parameters |
| `docs/rest_api` | REST interface documentation |
| `docs/smart_contracts` | Smart contract documentation |
| `docs` Unity guides | Steps for Unity integration |
| `main.js`, `package.json` | Electron main process and project manifest |

## Documentation and license
The integration guides sit in the repository `docs` folder, and the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-network-status.md">ZENZO network status page</a> shows how to read the current state of the ecosystem tools. The wallet that signs Forge transfers is the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-core-wallet-explained.md">ZENZO Core desktop wallet</a>; its <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current release</a> carries the signing and transfer tools the Forge calls. ZENZO Forge is released under the CC0 1.0 Universal license, and the repository states this in its license file. The companion wallet and the rest of the pack are described in the [ZENZO profile](https://github.com/ZENZO-coin/ZENZO-coin) and the [ZENZO Core Wallet README](https://github.com/ZENZO-coin/ZENZO-Core-Wallet). For questions about a transfer, collect the transaction id and the Forge log lines before you open an issue on the repository.
