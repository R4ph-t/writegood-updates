# writegood-updates

The public update feed and downloads for WriteGood for Mac, served at <https://updates.writegood.io> by a Render
static site (`render.yaml`; no build, publish directory `.`).

- `appcast.xml`: Sparkle's feed, the one every installed copy reads.
- `staging/appcast.xml`: the next release's candidate, checked on the VM before it goes live.
- `WriteGood-x.y.z.md`: the last three releases' notes.
- The DMGs aren't in git: GitHub refuses files over 100 MiB, and a DMG is about 220 MB. They're assets of this repo's
  `downloads` release, served at `https://updates.writegood.io/download/WriteGood-x.y.z.dmg` through the redirect rule
  in `render.yaml` (`/download/*` to the release's asset URLs).
- `index.html`: the download page.

Nothing else belongs here, and never a key or a certificate. Every commit comes from `make release-stage` or
`make release-publish` in the private WriteGood repo (`apps/macos/Scripts/release/`), whose guard refuses any other
file. This repo is public: a key pushed by mistake counts as leaked and must be rotated.
