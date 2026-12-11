---
name: bump-cache
description: Changer le numéro de cache ?v= de style.css, data.js et fx.js. À utiliser après toute modif de l'un de ces trois fichiers, avant de pousser, sinon les visiteurs gardent l'ancienne version.
---

Détail du mécanisme : section « Cache-busting » de `CLAUDE.md`. Le numéro est une date `AAAAMMJJ`, identique partout (7 modèles dans la racine : `index`, `discographie`, `clips`, `tierlist`, `404`, `release`, `year`).

1. Lire le numéro actuel : `grep -ho '?v=[0-9]*' *.html | sort -u` (une seule valeur attendue).
2. Remplacer dans les modèles (Git Bash, racine du site) : `sed -i 's/?v=ANCIEN/?v=NOUVEAU/g' *.html`. NOUVEAU = date du jour, différente de l'ancien (sinon rien ne change).
3. `python tools/build_share.py` : recopie le numéro dans `release/*.html` et `year/*.html` (générés, jamais à la main).
4. Contrôler : `grep -ho '?v=[0-9]*' *.html release/*.html year/*.html | sort -u` doit afficher UNE seule ligne = NOUVEAU.

Si `data.js` a aussi changé, le build de l'étape 3 couvre les deux besoins (un seul passage suffit).

Checklist
- [ ] Une seule valeur `?v=` dans tout le site, la nouvelle
- [ ] `build_share.py` lancé après le `sed`
- [ ] Rien modifié à la main dans `release/` ni `year/`
