# Producer.ai Archiver

This is a standalone backup script that uses Playwright to automatically log into Producer.ai and download your entire library (M4A audio, cover images, and all generated metadata).

## Prerequisites
1. You must have [Node.js](https://nodejs.org/) installed (version 18+ recommended).
2. It's recommended to have a stable internet connection.

## Installation
Open your terminal or command prompt in this directory, and run:

```bash
npm install
```

This will install the requirements (Playwright for browser automation, and p-queue for concurrent downloading) and download the necessary browser binaries.

## Usage
Simply run the archiver script:

```bash
node archiver.mjs
```

### What happens when you run it?
1. The script will open a visible Chromium browser window and navigate to Producer.ai.
2. It will wait for you to log in. **Once you log in**, it will save your session cookies locally to `producer_auth.json` so you don't have to log in on subsequent runs.
3. It will scan your entire "My Songs" library using their API.
4. It will save the library manifest to `producer_backup/producer_manifest.json`.
5. It will begin downloading all your tracks (Audio, Image, and a clean `meta.json` with all tags, prompts, lyrics, and metadata) into `producer_backup/`.

The script runs concurrently. If the script crashes or you need to stop it, you can simply run `node archiver.mjs` again. It will skip over already fully downloaded songs and pick up right where it left off!

## Notes
- To force a fresh login, delete the `producer_auth.json` file.
- The `producer_backup` folder will be created in the same folder where you placed this script.
- Do not share your `producer_auth.json` file with anyone once created, as it contains your authentication cookies.
