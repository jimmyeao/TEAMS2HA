# Teams2HA releases

**Publication is on hold.** Both Windows installers need a Tauri updater
signature after Authenticode signing. The existing updater key is available
in Actions. The step that returns the final installers to that signing
environment still needs review and approval. Leave the release in draft.

## Build and stage

An owner push of a new `vX.Y.Z` tag on reviewed `master` history queues one
draft. The macOS build supplies the Apple Silicon DMG. The Windows build
uses temporary NSIS bundles because Tauri sets the bundle type in the app
during packaging. Only these files go into `certum-teams2ha-inputs`.

- `tauri.conf.json` from the tagged commit, before version stamping
- `x64/teams2ha.exe`
- `arm64/teams2ha.exe`

The draft contains the installation notes, changelog and one queue marker.
Keep the marker intact. Changes to the workflow, Tauri configuration or
NSIS template require a review of the signing inputs before the next tag.

## Before publication

1. Sign and timestamp both apps. Package each verified app with the reviewed
   per-user NSIS recipe. Sign and timestamp both installers.
2. Extract each installer without running it. Check the embedded app against
   the corresponding signed input, verify publisher and timestamp on all four
   files, and compare the draft asset digests with the verified installers.
3. Sign the **final** installers with the existing Tauri updater key. Verify
   both detached signatures against the public key in `tauri.conf.json`.
   Include both platforms in one `latest.json`.

   | Platform | Installer and matching `.sig` |
   | --- | --- |
   | `windows-x86_64` | `Teams2HA_X.Y.Z_x64-setup.exe` |
   | `windows-aarch64` | `Teams2HA_X.Y.Z_arm64-setup.exe` |

4. Check all six assets, including the DMG and manifest. An installer change
   invalidates its updater signature and the manifest. Stop on any mismatch.
5. Obtain separate publication approval. After publication, download both
   Windows installers and compare them with the verified copies.
