---
name: ajout-son
description: Ajouter un son, un single, un EP/album, une exclusivité SoundCloud ou un feature sur saint.archive (data.js, pochette, miniature, tracklist, page de sortie, fil d'accueil). À utiliser quand l'utilisateur donne un nouveau titre ou une pochette.
argument-hint: "<titre, type, date, liens Spotify/SoundCloud, pochette>"
---

Demande : $ARGUMENTS. Règles (rien d'inventé, miniature obligatoire) et chemins des images : `CLAUDE.md`. Format des champs : commentaire au-dessus de `releases: [` dans `data.js`. Fil « Latest » et « On this day » de l'accueil, page `release/<id>.html`, sitemap : **automatiques** à partir de `date`, rien à y ajouter.

1. Choisir la liste : `releases` (sur Spotify), `soundcloud` (exclu SoundCloud, pas sur Spotify), `features` (artiste principal = `artist: "..."`, invités = `with: [...]`). Plus récent en tête.
2. Pochette : copier en `img/cover-<released|soundcloud|featuring>/cover-<nom>.jpg` (640 px carrés, ~30-80 Ko), puis la miniature **400x400 jpg** du même nom dans `img/t/cover-<dossier>/`. `ls` les deux pour vérifier. Pas de pochette : `file = null` (pierre vide). `HD` (1200 px, `img/hd/`) est facultatif.
3. Ajouter l'appel `item(dossier, "cover-x.jpg", "TITRE", { ... })` :
   - Single : `type: "Single", date, spotify: "https://open.spotify.com/track/ID", length: "2:21"`.
   - EP / Album : `type, date, tracks: N, spotify: ".../album/ID", length: "20 min"` (ou `1h 11min`) et `songs: [["Titre","2:36","<id piste Spotify>"], ...]`.
   - Exclu SoundCloud : `date, soundcloud: "https://soundcloud.com/1300saint/<slug>", length` ; EP : `type: "EP", tracks: N, songs: [{ title, length, url }]`. Option `with: [...]`, `artist` si ce n'est pas lui.
   `date` = `AAAA-MM-JJ` (ou `AAAA-MM`, `AAAA`). Titre exact, majuscules et ponctuation comme sur la plateforme.
4. Deezer / Apple Music : entrée dans `STREAMS` (fin de `data.js`), clé = id de page (slug du titre, ex. `"newdrug2"`), seulement avec des liens vérifiés.
5. Clip déjà sorti pour ce son : `/ajout-clip` (champ `rel` = id de la page).
6. Vérifier que l'id est unique et le résultat :
   `node -e "global.window={};eval(require('fs').readFileSync('data.js','utf8')+';global.D=DATA');const l=[...D.releases,...D.soundcloud,...D.features];const t=l.find(x=>x.title==='TITRE');console.log(t&&t.id,t&&t.date,l.length,new Set(l.map(x=>x.id)).size)"` : id affiché, les deux derniers nombres égaux.
7. `python tools/build_share.py` (génère `release/<id>.html`, `img/og/`, sitemap), puis `/bump-cache`.
8. Ouvrir `discographie.html` et `release/<id>.html` : pochette, durée, tracklist, liens.

Checklist
- [ ] Date, durée, liens et tracklist vérifiés à la source, rien d'inventé
- [ ] Pochette ET miniature `img/t/` présentes (jpg)
- [ ] `tracks` = nombre de pistes de `songs` pour un EP/album
- [ ] Id unique (commande de l'étape 6)
- [ ] `build_share.py` puis `/bump-cache` faits ; `release/` et `year/` non édités à la main
- [ ] Pas de commit / push sans demande
