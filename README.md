# Image ZIP Collector

A Chrome and Edge extension (Manifest V3) for collecting images while you browse. Hold **O** and click the images you want, on any number of pages, then download them all as one ZIP.

Everything runs on your machine. There is no server, no analytics and no third-party code.

![Selecting images on a page](store/screenshots/en-1-select.png)

## Usage

| Action | How |
|---|---|
| Add or remove an image | Hold `O` and click it, or use the right-click menu |
| Download the ZIP | Hold `O` and right-click, press `Alt+Shift+Z`, or use the popup |
| Review the selection | Open the popup to see thumbnails, remove items or clear the list |

The interface is available in English and Spanish.

## Install from source

1. Clone this repository.
2. Open `chrome://extensions` (or `edge://extensions`) and turn on **Developer mode**.
3. Choose **Load unpacked** and select the repository folder.

After changing code, reload the extension and any open tabs.

## How it works

```mermaid
flowchart LR
  Page[Content script] -- toggle image --> SW[Service worker]
  SW -- selection --> Storage[(chrome.storage.local)]
  SW -- fetch in original tab --> Page
  SW -- build ZIP --> Off[Offscreen document]
  Off -- blob URL --> SW
  SW --> DL[Browser download]
```

| File | Responsibility |
|---|---|
| `content.js`, `content.css` | Detects the gesture, marks selected images, fetches from inside the page |
| `background.js` | Owns the selection, context menu and shortcut, and coordinates the download |
| `offscreen.js` | Downloads whatever is still missing and assembles the archive |
| `zip.js` | Writes the ZIP format |
| `popup.*` | Selection review and download button |

### Design notes

- **ZIP writer without dependencies.** Images are already compressed, so files are stored rather than deflated. That reduces the format to headers, a CRC-32 per file and a central directory, in about 100 lines including file naming.
- **Two ways to fetch.** Some sites only serve an image to their own pages. The extension first asks the original tab, if it is still open, and falls back to fetching the URL itself.
- **Serialized writes.** `chrome.storage` has no transactions, so quick clicks could overwrite each other. Changes to the selection go through a promise queue.
- **Offscreen document.** Service workers in Manifest V3 cannot create blob URLs, so the archive is built in an offscreen document.
- **`blob:` images** only exist inside the page that created them. They are converted to data URLs when selected.

### Limitations

- The archive is built in memory, so very large selections are limited by available RAM.
- There are no automated tests yet.

## Permissions

The extension asks for access to all sites because it has to work on whichever page you choose and fetch images from their hosts. The [privacy policy](store/PRIVACY.md) explains each permission.

## Packaging

`powershell -File build.ps1` creates `dist/image-zip-collector-<version>.zip`. Store listing text and images are in [`store/`](store/).
