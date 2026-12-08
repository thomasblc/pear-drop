# Pear Drop

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/built-with-pears-light.svg">
  <img alt="Built with pears" src="docs/built-with-pears-dark.svg" width="200">
</picture>

**A desktop app that sends files straight from one computer to another over a peer-to-peer network, with no account, no upload and no server, and that updates itself over the same network.**

<img alt="Pear Drop" src="docs/screenshot.png" width="800">

## What it does

- **Send.** Drop files or a folder, get a `peardrop://` link and a QR code.
- **Receive.** Paste the link and the files come straight from the sender's computer.
- **Nearby.** Devices behind the same public IP appear in a list, one click to send.
- **Resume.** A transfer that stops (app closed, network change) picks up where it stopped, and several peers can seed the same files (`CHANGELOG.md`, 1.0.9).
- **Over-the-air updates.** A new version published from the developer's laptop reaches every installed copy peer to peer, and each copy downloads only the changed blocks.

## How it works

| Step | What happens | Built on |
| --- | --- | --- |
| Share | The files become a Hyperdrive. Its public key is the link. | Hyperdrive, Corestore |
| Find | Both apps join a topic on a distributed hash table and punch through NATs to connect directly. | Hyperswarm, HyperDHT |
| Transfer | Blocks stream over an end-to-end encrypted connection (Noise) and are checked against a Merkle tree. | Hypercore |
| Update | The app is staged to a `pear://` link that every copy watches. | Pear, pear-runtime |

The same building blocks are how a phone can fetch a model or an update from a nearby device when there is no reliable connection to a server.

## Run it

Requirements: macOS on Apple silicon, Node.js 22 or newer, Xcode command line tools.

```bash
npm run install:mac
npm start
```

Two copies on one machine need their own port, name and storage:

```bash
npx electron-forge start -- --no-updates --name Laptop2 --port 3142 --storage /tmp/pear-drop-2
```

To ship your own updates (needs the Pear CLI, `npm i -g pear`): run `pear touch` once and put the link in `package.json` under `upgrade`, then `npm run ship` to package, build and stage, and `bash scripts/ship.sh seed` on an always-on machine to keep it reachable.

## Privacy

A link is a read capability: anyone who has it can download its files while a peer is seeding. Stop sharing closes it. Data is encrypted between peers and never stored on a third-party server. The default device name is a random `Pear Drop XXXX`, never the computer's name.

## Licence

Apache 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Pear Drop started from [hello-pear-electron](https://github.com/holepunchto/hello-pear-electron) by Holepunch.

Part of Minna, an open-source on-device voice agent for low-cost phones.
