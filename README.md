# Aha desktop releases

This repository hosts official Aha desktop installers, signed update bundles, and the Aha Web Clipper Chrome extension.
Application development and source control are maintained separately.

## Downloads

Use the assets on the [Releases page](https://github.com/atinput/aha-releases/releases).
Use the latest release marked **Latest**.

- **macOS on Apple Silicon.** Download `Aha_<version>_aarch64.dmg` for a manual installation or use the built-in updater.
- **Windows 11 Home or Pro on x64 PCs.** Quit Aha and run `Aha_<version>_x64-setup.exe` for an installation or upgrade. Windows may show an unknown-publisher prompt because the installer is unsigned.

### macOS updates

The organization feed was introduced in `0.1.5`. Install the latest DMG manually
once when upgrading from `0.1.4` or earlier to switch from the retired personal feed.
Starting with `0.1.17`, Aha downloads and verifies updates in the background by default.
When ready, the Settings icon shows **Finish update**. Click it to open **General**,
then choose **Relaunch to update**. A normal quit also applies a ready update for the
next launch. Save edits and finish active agent work before restarting or quitting.

In **Settings → General → Aha updates**, turn off **Automatically download updates**
to download each update yourself with **Download the latest**. The preference is
saved across launches. **Check for updates** stays available anytime; **Aha → About
Aha** shows the same release notes and controls. Earlier clients retain their older
update controls until they install this version. These releases remain a Mac pilot;
clean-Mac rollout checks and Apple Developer ID notarization are pending.

## Chrome extension — Aha Web Clipper

[Download Aha Web Clipper v0.3.0](https://github.com/atinput/aha-releases/releases/download/v0.1.8/Aha-Web-Clipper-0.3.0.zip)
to save web pages, selected passages, and PDF documents into Aha.

1. Download and extract the ZIP. Keep the extracted folder somewhere permanent.
2. In Chrome 123 or newer, open `chrome://extensions` and enable **Developer mode**.
3. Click **Load unpacked** and select the extracted `Aha-Web-Clipper` folder containing `manifest.json`.
4. Open your Aha workspace in Chrome, then choose **Settings → Chrome extension → Connect Chrome extension**. Click **Connect Chrome extension** on the setup page.
5. Pin **Aha Web Clipper** in Chrome's extensions menu. Open a page, click the clipper, and save it to Aha.

Aha must be running and reachable from Chrome. You can also connect from the
clipper's **Connection → Connect to Aha** menu by entering your Aha web server URL.
The default is `http://localhost:3000`; use your actual server address if different.
Remote servers require HTTPS. The extension does not start an Aha server.

This is a manual installation, not a Chrome Web Store listing. For later updates,
replace the files in the same extracted folder, click **Reload** on
`chrome://extensions`, and refresh open pages. The ZIP includes installation notes
and the bundled reader's license.

## Update feed

The updater endpoint is:

```text
https://github.com/atinput/aha-releases/releases/latest/download/latest.json
```

Each release contains a versioned macOS update archive and its signature. The app
verifies updates with its embedded public key. Signing private keys and user
workspace data are never published here.

This is a release distribution repository. Its automatically generated source
archives contain only this repository's documentation.
