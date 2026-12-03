# perseus-cef

CEF built from source with the proprietary codecs (H.264, AAC, HEVC) that the
official builds leave out, for the [Perseus browser](https://github.com/GabrielSantos23/Perseu-Browser-GPUI).

Everything comes from the official sources (CEF's `automate-git.py`, Chromium,
Microsoft's SDK) and is built in the open on GitHub Actions; the GN args of
each build are published beside it.

Perseus's own changes to CEF and Chromium are in `patches/`, copied from the
browser's `patches/cef` (see its `docs/codecs.md`), and go in right after the
checkout: `cef-*.patch` into CEF, `chromium-*.patch` into Chromium.

Build: Actions > Build CEF > Run workflow (platform `windows64`). The build
is a chain of 5-hour jobs and takes about a day. The version is in
`CEF_VERSION`.

H.264, AAC and HEVC are covered by patents in many countries: whoever
distributes these binaries is responsible for any licences that requires.

Adapted from [KodeinKoders/BoCEFwPC](https://github.com/KodeinKoders/BoCEFwPC)
(MIT, see LICENSE).
