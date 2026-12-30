# Quest for meaning

[Français](README.md) · [Rights](RIGHTS.md) · [Roadmap](ROADMAP.md)

Documentary project by Steve Prud’Homme. Visit on 5 December 2026.

## Install and restore
1. Install Git and Python 3.11 or later.
2. Obtain the original files listed in `source-manifest.json`.
3. Restore: `python tools/import_sources.py "C:/path/Downloads"`.
4. Validate: `python tools/verify.py`.

## Usage
Photographs, labels, audio and reports are in `private/work` after restoration.
For Windows 11 rendering, install FFmpeg, Python and, as required, Pillow and multilingual Chatterbox. Supply authorized original media and voice reference; consult the restored original instructions. Set `CHATTERBOX_INSTALL` and, where applicable, `VISITE_SOURCE` / `VISITE_WORK`. Run `python tools/run_video.py -- --help` for options. Full rendering has not been retested.
For an existing report, install TeX Live or MiKTeX with XeLaTeX, Biber and biblatex-apa, then run `python tools/build_report.py "<path-to-report.tex>"`. The original template and media are preserved.

## Layout
- `tools/`: restoration, validation, build.
- `src/`: video engine, where available.
- `private/`: original files, untracked.
- `.github/`: CI and contribution templates.

## Licence
GPL-3.0-or-later for original code; see [RIGHTS.md](RIGHTS.md) for content restrictions.
