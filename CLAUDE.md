# CLAUDE.md — Memory Screen Saver Plus X — Release Packages

This repo is the **public download point** for Memory Screen Saver Plus X installers. It is
separate from the private application source repo (`MemoryScreenSaverPlusX`).

## Rule: never include the application's source code

This repo may only ever contain:

- `README.md`
- `version.json` — release/update-check metadata, rewritten each release
- `release-notes/v<version>.md` — per-release notes
- `scripts/` — release-publishing tooling (e.g. `Push-Release.ps1`)
- `.gitattributes` — `export-ignore` so GitHub's auto "Source code" archives stay empty

It must **never** contain Memory Screen Saver Plus X's application source code (`.cs`, `.csproj`,
`.axaml`, or any other project source/build artifact from the private repo). Scripts that manage
*this* repo's own releases are fine here; the application itself is not.

Installer binaries are published as GitHub Release assets (`gh release create`/`gh release
upload`), never committed to git — see `scripts/Push-Release.ps1`'s header comment for why (they
already run 60-100+ MB and only grow; GitHub Releases has no git-history cost, unlike committing
them or tracking them with Git LFS).

**Minimal release assets:** Windows `.exe` installer(s) + macOS `.tar.gz` (or signed `.dmg`/`.pkg`).
No `checksums-*.txt` sidecars — SHA-256 lives in `version.json`. GitHub always shows auto
"Source code" zip/tar.gz links for the tag; those are not product packages (`.gitattributes`
keeps them empty).

## winget manifests

The winget package is `QuietHoursSoftware.MemoryScreenSaverPlus` in `microsoft/winget-pkgs`. The manifest
files are kept in the private source repo under `docs/winget/manifests/`, not here.

Every version's `locale.en-US.yaml` must include this line, directly after `PublisherSupportUrl`:

```
PrivacyUrl: https://www.memoryscreensaverplus.com/faq.html
```

A winget moderator required it under repository policy 1.5.1 (PR 460322, December 2026), because the app
reads the user's photo/video folders. A manifest without it will be sent back. When creating the manifest
for a new version, copy it from the previous version and confirm the line is still there before opening
the PR. If the privacy text moves to a different page, update the URL here and in the manifest.

In `installer.yaml`, leave `DisplayVersion` out of `AppsAndFeaturesEntries` unless it differs from
`PackageVersion`. The winget-pkgs validation bot flags a matching value and asks for it to be removed
(PR 460322, December 2026). Copy new manifests from 2.9.51 or later; the 2.9.33 folder still has the old line.

## Publishing a release

Run `scripts/Push-Release.ps1 [-Version <ver>]` from a machine with a local checkout of the
private source repo, with its installers already built (`dist/` populated). See the script's
header comment for full prerequisites and options (`-Force`, `-DryRun`, `-SourceDistDir`).

For a Microsoft Store submission the same script can also upload the Windows installer to the Store
package host (Cloudflare R2, `https://downloads.memoryscreensaverplus.net/downloads/<version>/<file>`):
add `-UploadStorePackage` to a normal publish, or run `-StorePackageOnly` for a version that is already
published. It never overwrites an existing key, verifies HTTP 200 / no redirect / `Content-Length` /
SHA-256, and prints the Package URL for Partner Center. It needs Node + `wrangler login` once; no secret is
stored in this repo. `scripts/Test-StorePackage.ps1` is a standalone checker (no repo, Node or credentials)
to prove the public URL works from another machine or network.
