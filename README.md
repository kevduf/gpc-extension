# Global Privacy Control Extension

Sends the [GPC](https://globalprivacycontrol.org/) signal to websites: "do not sell or share my data."

## Install

1. **Code** > **Download ZIP**. Unzip.
2. Open `chrome://extensions`.
3. **Developer mode**: ON.
4. **Load unpacked**. Select the folder with `manifest.json`.

## Verify

Open the [test page](https://global-privacy-control.vercel.app/). It should show:

- Header present: `Sec-GPC: "1"`
- DOM signal present: `navigator.globalPrivacyControl: true`