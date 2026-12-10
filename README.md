# brief releases

Public releases and the update feed for **brief**: one place for a project's technical settings (frame rate, formats, colour, app and renderer versions, naming, render settings), kept as a plain `.brief` file that scenes are compared with.

## Install

1. Install [Node.js](https://nodejs.org) 20 or newer.
2. Download `brief-X.Y.Z.zip` from the [Releases](https://github.com/honear/brief-releases/releases) page and unzip it anywhere.
3. On Windows, double-click `brief.cmd`. Elsewhere, run `npm install` and then `npm start` in the folder.

## Updates

An installed copy asks this repository which version is the latest and shows what is new in Settings. "Update and restart" downloads the package, checks it, replaces the app's files and restarts. Your briefs, your settings and what the app remembers are not part of a package, so they stay as they are. Looking for updates can be switched off in Settings.

## What a release holds

- `brief-X.Y.Z.zip`: the app, for a first install.
- `brief-X.Y.Z.tgz`: the same files, which installed copies update from.
- `latest.json`: the version, its notes, the package's address, its SHA-256 and its signature.

Every package is signed with brief's release key (Ed25519). A copy installs nothing that is not signed with it.
