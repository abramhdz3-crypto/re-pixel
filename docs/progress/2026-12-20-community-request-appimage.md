# 2026-12-20 — Community request 10: an AppImage for Linux

`docs/community-requests.md` has a tenth request, from [GitHub issue #29](https://github.com/juansebsol/re-pixel/issues/29):
RePixel as an AppImage, one file that runs on most Linux systems without installing anything.

Today there are a `.deb`, an `.rpm` and a `.tar.gz`, and a Flatpak is planned (request 4). The entry notes that the two
formats can both be offered, and describes what an AppImage would take:
- built from what `package.sh` already makes, with nothing else bundled, since the programs need only glibc 2.35 and
  libgcc_s;
- the licence of the AppImage runtime, which is shipped inside every file, checked against the Craft licence list first;
- built and checked in CI with the other Linux packages.

Nothing is built yet.
