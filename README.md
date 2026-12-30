# Quête de sens

[English](README.en.md) · [Droits](RIGHTS.md) · [Feuille de route](ROADMAP.md)

Projet documentaire de Steve Prud’Homme. Visite du 5 décembre 2026.

## Installation et restauration
1. Installer Git et Python 3.11 ou ultérieur.
2. Rassembler les fichiers originaux listés dans `source-manifest.json`.
3. Restaurer : `python tools/import_sources.py "C:/chemin/Telechargements"`.
4. Valider : `python tools/verify.py`.

## Utilisation
Les photographies, cartels, voix et rapports sont dans `private/work` après restauration.
Pour le montage sous Windows 11, installer FFmpeg, Python et, selon le projet, Pillow et Chatterbox multilingue. Fournir les médias et la référence vocale autorisée. Consulter le mode d’emploi original dans le dossier restauré. Configurer `CHATTERBOX_INSTALL` et, quand applicable, `VISITE_SOURCE` / `VISITE_WORK`. Lancer `python tools/run_video.py -- --help` pour les options du moteur. Le rendu complet n’a pas été retesté ici.
Compte rendu, si présent : installer TeX Live ou MiKTeX avec XeLaTeX, Biber et biblatex-apa, puis `python tools/build_report.py "<chemin-vers-le-rapport.tex>"`. Le gabarit original et les médias ne sont pas modifiés.

## Organisation
- `tools/` : restauration, tests et compilation.
- `src/` : moteur de montage, lorsque disponible.
- `private/` : fichiers originaux, non versionnés.
- `.github/` : CI et modèles de contribution.

## Licence
GPL-3.0-or-later pour le code original. Voir [RIGHTS.md](RIGHTS.md) pour les contenus documentaires. Les métadonnées sont conservées sans transférer les médias privés.
