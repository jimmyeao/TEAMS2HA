# Teams2HA releases

A tag only creates a draft. Each release is signed, checked and approved
before it is published. Both Windows installers need two signatures, in this
order: Authenticode first, then the Tauri updater signature over the final
file. v1.3.16 was the first release published this way.

## Build and stage

An owner push of a new `vX.Y.Z` tag on reviewed `master` history queues one
draft. The macOS build supplies the Apple Silicon DMG. The Windows build
uses temporary NSIS bundles because Tauri sets the bundle type in the app
during packaging. Only these files go into `certum-teams2ha-inputs`.

- `tauri.conf.json` from the tagged commit, before version stamping
- `x64/teams2ha.exe`
- `arm64/teams2ha.exe`

The draft contains the installation notes, changelog and one queue marker.
Keep the marker intact. When editing the draft through the API, always send
`tag_name`, otherwise GitHub clears it and the queue cannot find the draft.
Never move or reuse a tag: if a draft is abandoned, use the next version.
Changes to the workflow, Tauri configuration or
NSIS template require a review of the signing inputs before the next tag.

## Before publication

1. Sign and timestamp both apps. Package each verified app with the reviewed
   per-user NSIS recipe. Sign and timestamp both installers.
2. Extract each installer without running it. Check the embedded app against
   the corresponding signed input, verify publisher and timestamp on all four
   files, and compare the draft asset digests with the verified installers.
3. Sign the **final** installers with the existing Tauri updater key, using the
   SHA-256 hashes verified in step 2:

   ```sh
   gh workflow run sign-updater.yml -f tag=vX.Y.Z \
     -f x64_sha256=HASH -f arm64_sha256=HASH
   gh run download RUN_ID -n updater-signatures
   ```

   The workflow only accepts installers in a draft that match those hashes. It
   checks both signatures against the public key in `tauri.conf.json` and
   returns them as an artifact, kept for 7 days. It does not change the release.
   Put each `.sig` beside its verified installer, then verify both again locally
   and include both platforms in one `latest.json`.

   | Platform | Installer and matching `.sig` |
   | --- | --- |
   | `windows-x86_64` | `Teams2HA_X.Y.Z_x64-setup.exe` |
   | `windows-aarch64` | `Teams2HA_X.Y.Z_arm64-setup.exe` |

4. Check all six assets, including the DMG and manifest. An installer change
   invalidates its updater signature and the manifest. Stop on any mismatch.
5. Install the signed build over the previous version and test it.
6. Obtain separate approval for that exact draft, then publish it as the latest
   release. Don't publish from the GitHub page, which skips the final checks.

## After publication

1. Download all six assets and
   `releases/latest/download/latest.json` without signing in, and compare them
   with the approved files.
2. Use "Check for updates" on a PC running the previous version. Drafts are
   invisible to the updater, so this cannot be tested earlier.
3. If either check fails, return the release to draft straight away. That makes
   the previous version the latest again and stops further updates, but PCs that
   have already updated stay on the new version.
