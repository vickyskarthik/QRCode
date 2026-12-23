# QRCode

A 3D haunted mansion that breaks apart into a scannable QR code when you tap it. Runs entirely in the browser, with no backend and no build step.

- Tap the mansion to reveal the code, tap again to rebuild it
- Drag to look around
- Type any link, pick a look (Midnight, Blood moon, Storm), and save the code as a PNG

## Run it

Open `index.html`, or serve the folder with `python3 -m http.server`.

To host it on GitHub Pages: Settings > Pages > Deploy from a branch > `main`, `/ (root)`.

## Change the default link

Edit the `value` of `<input id="url">` and the `href` of `<a id="go">` in `index.html`.

## Credits

[three.js](https://threejs.org) r128 and [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4 (MIT). Fonts: IM Fell English and Alegreya Sans (SIL Open Font License).
