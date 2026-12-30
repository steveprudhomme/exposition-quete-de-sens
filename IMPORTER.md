# Récupération du dépôt original / Restore original repository

Ce fichier Git bundle contient **tous les fichiers versionnés** (y compris scripts, CI et modèles), l’historique et le tag v0.1.0, sans les médias privés. Télécharger `source-v0.1.0.bundle` puis :

```sh
git clone source-v0.1.0.bundle projet
cd projet
git tag -l
python tools/verify.py
```

This Git bundle contains the complete tracked source, commit history and v0.1.0 tag. Download and clone it using the commands above. Private media are excluded.
