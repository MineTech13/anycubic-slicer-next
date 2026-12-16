# Contributing

Thanks for helping Linux users run Anycubic Slicer Next. This repo only handles **packaging**: turning Anycubic's official `.deb` into a Flatpak and an AppImage. Bugs in the slicer itself belong with [Anycubic](https://www.anycubic.com/pages/anycubic-slicer-next).

## Reporting problems

Use the [bug report form](../../issues/new/choose). The most useful reports include the package format, distro, Wayland or X11, GPU driver and the terminal output from launching the app.

Test results are welcome too: "works on distro X with GPU Y" helps others decide, and helps narrow down launcher workarounds.

## Changing the code

1. Fork the repo and create a branch.
2. Build and test locally (see [Build locally](README.md#build-locally)):
   ```bash
   scripts/build-appimage.sh && scripts/test-appimage.sh dist/*.AppImage
   scripts/build-flatpak.sh && scripts/test-flatpak.sh build/site/repo
   ```
3. Run `shellcheck` on the scripts you touched. CI also runs it, plus `actionlint`.
4. Open a pull request. CI builds and tests both formats on every PR but never publishes.

Launcher workarounds should stay **overridable**: respect a variable the user already set instead of overwriting it, and document it in the troubleshooting table.
