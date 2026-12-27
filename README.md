# Call of Duty: Advanced Warfare for iPhone and iPad · Build your own IPA

Build **Call of Duty: Advanced Warfare** (Xbox 360, 2014) as a native iOS app from your own discs. GitHub supplies the Mac, so you can start the build from a phone. No emulator and no JIT. This port covers the campaign only.

**[Open the phone build guide](https://ibuhs.github.io/xbox360-ipa/#CODAdvancedWarfareiOS)** · [Create a private copy](https://github.com/ibuhs/xbox360-ipa/generate) · [Advanced Warfare on PortLibrary](https://portlibrary.com/port/call-of-duty-advanced-warfare-ios/)

The port is the work of [ibuhs](https://github.com/ibuhs/CODAdvancedWarfareiOS). This repository is the [xbox360-ipa](https://github.com/ibuhs/xbox360-ipa) builder with Call of Duty: Advanced Warfare already selected. The game files have to come from discs you own.

## What you need

- A free GitHub account
- Both Xbox 360 discs as full, unpacked ISO images. Disc 1 is enough for the build, but the game also needs two packages from Disc 2
- An iPhone or iPad on iOS or iPadOS 26 or later, which the Metal renderer needs
- Your own signing or sideloading tool
- A computer with Python 3 to copy the two packages out of Disc 2

| Disc | Media ID | Version | Used for |
| --- | --- | --- | --- |
| Disc 1, game disc | `4FA17C64` | 0.0.0.10 | `default.xex` for the build, and the ISO to play |
| Disc 2, install disc | `4469A909` | 0.0.0.7 | Two packages with textures and loading movies |

Other revisions are refused, because the files are checked by SHA-256.

## Build

1. **Create a private copy.** Make a new repository from the [builder template](https://github.com/ibuhs/xbox360-ipa/generate) and choose **Private**. The build does not run in a public repository.
2. **Prepare the game.** In your copy, open **Actions → 1. Prepare game → Run workflow** and enter `CODAdvancedWarfareiOS`. This imports the port and creates a draft release.
3. **Get `default.xex`.** Open the [phone build guide](https://ibuhs.github.io/xbox360-ipa/#CODAdvancedWarfareiOS), tap **Choose ISO from Files** and pick your Disc 1 image. The page reads the image on your device and does not upload it. Keep the file name.
4. **Start the build.** In your copy, open **Releases** and edit the `game-input` draft. Attach `default.xex` in the **Attach binaries** box, then choose **Publish release**. The build starts by itself.
5. **Download your IPA.** Open **Actions → 2. Build unsigned IPA**, select the finished run and download **unsigned-ipa** under **Artifacts** within three days. Unzip it once.

Our own run took about a minute and a half. macOS runners use up the included Actions allowance faster than Linux ones, so check your [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) first.

## Install and play

1. Copy the two packages out of Disc 2. On a computer, download this repository and run this in its `port` folder:

   ```sh
   python3 tools/extract_install_content.py '/path/to/Disc 2.iso' packages
   ```

   It writes `4156091407406280` (1.98 GB) and `41560914051BF3C0` (2.13 GB).
2. Sign the IPA and install it.
3. Copy these three files into the app's Documents folder:
   - your Disc 1 image, named exactly `Call of Duty Advanced Warfare.iso`, with the spaces
   - `4156091407406280`
   - `41560914051BF3C0`
4. Open the app. The first launch installs both packages in about half a minute and then deletes the copies in Documents.
5. Press Start at the title, then A.

Use a gamepad or the touch controls. **Settings → Frame Rate** switches between 60 and 30 FPS, and 30 keeps a hot phone cooler.

## Status

These are the results ibuhs reports for the port. A build made on GitHub may behave differently.

| Area | State |
| --- | --- |
| iPhone Duo | 11.5 minutes of play with the frame rate set to 60, averaging 56.8 FPS |
| Campaign | The first mission in Seoul was played on a Mac. All 15 other maps were opened and played for about three minutes each by a script. No mission has been played to its end |
| Known crash | The game closed once on a Mac while a mission restarted. The cause is not known |
| Multiplayer and Exo Survival | Not supported. Choosing either one closes the game |

The [port's own README](port/README.md) covers controls, settings, performance and technical details.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| "Missing default.xex" in the guide | Choose the full ISO of Disc 1, not Disc 2 or an extracted folder |
| "Different game revision" | Compare the media ID of your disc with the table above |
| No build after publishing | Check that your copy is private, then run **2. Build unsigned IPA** on `main` |
| The build stops at the file check | Attach `default.xex` to the `game-input` release with its original name, then run the build again |

## Keep game files private

`default.xex` and the finished IPA contain the game's code. Keep them in your private copy, and never attach them to a public repository, an issue or a chat.

## Credits

- Port and builder: [ibuhs](https://github.com/ibuhs)
- Recompilation: [ReXGlue](https://github.com/rexglue/rexglue-sdk)
- Metal renderer: based on XeniOS and Xenia

The imported files keep their original notices. Call of Duty and all related names and characters belong to their respective owners. This project is not affiliated with them, Microsoft or Apple.
