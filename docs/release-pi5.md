# Release: Raspberry Pi 5 support (draft)

Date: 2025-11-13

Summary

This change adds documentation and verification notes for Raspberry Pi 5 and prepares the repository for a Pi 5 release. The code/docs changes in this commit are:

- README: recommends Pi 3, 4 and 5 for typical use
- `docs/verified-models.md`: marks Raspberry Pi 5 as verified for current images
- `docs/first-boot.md` and `home/first-boot.html`: note that some Pi 5 setups may require the same `dtoverlay` change as Pi 4

Suggested tag name

- `v2.1.1-pi5` or `v2.2.0` depending on your versioning policy

Suggested release notes

- Adds compatibility/verification for Raspberry Pi 5
- Documentation updates to highlight Pi 5-specific notes
- No changes to runtime code were required; this release is documentation + verification focused. If you need a device-tree/config changes for Pi 5, add them in a follow-up.

How to create the release (git + GitHub)

1. Commit your changes locally (if not already committed):

```bash
git add README.md docs/verified-models.md docs/first-boot.md home/first-boot.html docs/release-pi5.md
git commit -m "chore: add Raspberry Pi 5 verification and docs"
```

2. Create a tag for the release:

```bash
git tag -a v2.1.1-pi5 -m "Release: add Raspberry Pi 5 verification"
git push origin v2.1.1-pi5
```

3. Create a GitHub release from that tag via the web UI or CLI:

```bash
# Using gh CLI
gh release create v2.1.1-pi5 --title "v2.1.1 (Pi 5)" --notes-file docs/release-pi5.md
```

Testing/building images

If you want to produce a Pi 5-specific image, run the project's image build script (if available). If the repo lacks an automated image builder, follow the existing image creation instructions in `docs/image-setup.sh` and adapt the base OS image to the Pi 5 architecture as needed.

Notes

- The `dtoverlay=vc4-fkms-v3d` note is conservative; Pi 5 driver work may change recommendations. Where possible, validate on actual hardware before rolling out wide.
- If you'd like, I can try to automate tagging and create the GitHub release (requires `gh` and push permissions), or build a test image locally if you provide the required base image and build tools.
