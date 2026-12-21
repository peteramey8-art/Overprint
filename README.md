# Overprint

A riso print simulator that runs in the browser. Upload a photo or take one, and Overprint separates it into spot inks and prints it the way a Risograph would: grain, halftone, line or solid screens, misregistration, ink wear, and real-looking paper with fibres and tooth.

![Overprint](docs/screenshot.png)

## Features

- **Riso methods:** Grain touch, Halftone, Line screen, Solid and Smooth plates.
- **Inks:** up to 4 spot inks from the Riso range or custom colours, in print order, each with its own density. Suggest inks picks a set from the photo.
- **Paper:** stock colours or a custom colour, with Paper texture (fibres, tooth and flecks) and Ink soaks in (the ink follows the paper's surface).
- **Print texture:** dot size, misalignment, ink wear, and Cheap machine textures (stamp, photocopy, thermal, scanner) that can be stacked.
- **Loops:** boil, texture, depth, drift, misfeeds, beat sync and print run, with optional marks on random frames: handwritten notes, print-room marks (registration targets, crop marks, colour bars, job slugs, masking tape), stains (coffee rings, water drops, thumbprints, grease) and ink mishaps (set-off, smears, roller streaks, splatter, bleed). Save as GIF, MP4 video or a ZIP of frames.
- **Export:** JPEG or PNG at screen or 300 dpi print sizes, plus a ZIP of grayscale plates with crop and registration marks for a real Riso.
- **Looks:** save named looks, share them as look codes, and undo or redo. Your last session is remembered.
- Works on phones and desktops. Takes JPEG, PNG and WebP photos (not RAW files).

## Running it

Overprint is a single file, `index.html`, with no build step and no dependencies. Open it in Chrome, Safari, Firefox or Edge.

To host it free on **GitHub Pages**:

1. Push this folder to a GitHub repository.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute the app is live at `https://<your-username>.github.io/<repository-name>/`.

## Notes

- Everything runs on your device. Photos are never uploaded anywhere.
- MP4 saving uses WebCodecs, which works in recent Chrome, Edge and Safari. Where it isn't available, the app records a video another way or you can save a GIF.
- The only network request is for two Google Fonts (Jost and DM Mono). Without them the app falls back to system fonts.
