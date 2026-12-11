---
name: ajout-clip
description: Ajouter un ou plusieurs clips YouTube de 1300SAINT sur saint.archive (page Clips, page du son lié, fil d'accueil). À utiliser quand l'utilisateur donne un lien ou un id YouTube de clip.
argument-hint: "<lien YouTube, titre, date de mise en ligne, son lié>"
---

Demande : $ARGUMENTS. Règles générales (rien d'inventé, pas de paroles) : `CLAUDE.md`. Les clips sont dans `DATA.clips` de `data.js` (commentaire d'en-tête de la liste = format).

1. Réunir 3 infos fiables : `yt` (id seul : la partie après `youtu.be/` ou `v=`, sans `?si=...`), `title` (celui de la vidéo), `date` (mise en ligne, `AAAA-MM-JJ`). Une info manque ou est douteuse : la demander, ne pas deviner.
2. Chercher le son lié : son `id` = slug du titre (`release.html?r=<id>`, fichier `release/<id>.html`). Vérifier qu'il existe : `ls release/<id>.html`. S'il n'existe pas, `rel` est omis (clip sans page) ou le son est ajouté avant (`/ajout-son`).
3. Insérer en tête de `clips: [` (plus récent d'abord) : `{ title: "808s.", yt: "V04W1iurYMM", date: "2026-11-23", rel: "newdrug2" },`. Miniature et lien sont automatiques (`img.youtube.com`, déjà autorisé par la CSP) : pas d'image à ajouter.
4. Contrôle des données (doit afficher `0 0 0`) :
   `node -e "global.window={};eval(require('fs').readFileSync('data.js','utf8')+';global.D=DATA');const ids=new Set([...D.releases,...D.soundcloud,...D.features].map(x=>x.id));const y=D.clips.map(c=>c.yt);console.log(D.clips.filter(c=>c.rel&&!ids.has(c.rel)).length, D.clips.filter(c=>!c.yt||!/^\d{4}-\d\d-\d\d$/.test(c.date)).length, y.length-new Set(y).size)"`
   (rel inconnu, id ou date invalide, id en double).
5. `python tools/build_share.py` (régénère les pages `release/`, le sitemap), puis `/bump-cache` (`data.js` a changé).
6. Ouvrir `clips.html` : le clip est en tête avec date et son lié ; il apparaît dans « Latest » de l'accueil et sur la page du son.

Checklist
- [ ] id YouTube sans `?si=`, date au format `AAAA-MM-JJ`, aucune info inventée
- [ ] `rel` = id existant (vérifié) ou absent
- [ ] Commande de l'étape 4 : `0 0 0`
- [ ] `build_share.py` puis `/bump-cache` faits
- [ ] Pas de commit / push sans demande
