# CLAUDE.md — Muscu (FitnessTracker)

Ce fichier donne le contexte de l'application à Claude Code. Il faut le lire avant toute modification.

## 1. L'application en bref

**Muscu** est une PWA personnelle (en français) pour **suivre ses séances de musculation et ses objectifs**. Elle s'utilise surtout sur iPhone, installée sur l'écran d'accueil, en portrait, pendant l'entraînement à la salle.

Ce qu'elle permet :
- **Créer des modèles de séance** (Push, Pull, Legs…), rangés dans des **dossiers et sous-dossiers** colorés avec une icône.
- **Lancer une séance en direct** : séries à cocher, charge × reps, chrono de repos automatique, préremplissage depuis la dernière fois, mini-lecteur flottant quand on quitte l'écran de séance.
- **Faire un entraînement libre**, sans modèle.
- **Gérer des formats avancés** : supersets, circuits, **EMOM, AMRAP, HIIT, tours (rounds)**, pyramides, dégressifs (paliers de charge décroissants, `ct:'deg'` en modèle ; en séance, c'est une pyramide `gt:'py'` avec `pyr.dg=1`), et des types de séries (Normale, Échauffement, Drop set, Cluster, AMRAP, Échec).
- **Suivre ses progrès** : historique, records (PR, 1RM estimé), statistiques (volume, reps, durée), calendrier, carte des muscles travaillés, mesures corporelles (poids, masse grasse), objectifs et succès (badges Bronze → Diamant).
- **Synchroniser** ses données dans un fichier JSON d'un dépôt GitHub privé.

Repo : `itsj1/FitnessTracker`.

## 2. Stack et fichiers

Il n'y a **ni framework, ni build, ni dépendance**. Tout est en HTML, CSS et JavaScript natifs.

| Fichier | Rôle |
|---|---|
| `index.html` | **Toute l'application** (environ 2 900 lignes, 470 Ko) : CSS dans `<style>`, JS dans `<script>`. |
| `sw.js` | Service worker hors ligne (réseau d'abord, cache après 3 s). |
| `manifest.json` | Manifeste PWA (nom « Muscu », `standalone`, portrait, couleurs sombres). |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Icônes. |
| `README.md` | Quasi vide. |

Pour tester en local, il suffit d'un serveur statique (par exemple `python3 -m http.server`), puis d'ouvrir la page en vue mobile.

## 3. Architecture du code (`index.html`)

Le code est **très compact** : noms courts (`S`, `V`, `$`, `esc`, `uid`), une fonction par ligne, beaucoup de template literals. **Il faut garder ce style** et ne pas reformater ni « prettifier » le fichier.

### État global
- `S` : toutes les données, persistées dans `localStorage` sous la clé `K='muscu_v1'`.
  - `S.seances` : modèles (`tpl:true`) **et** séances réalisées (`from` = id du modèle, `free` = séance libre, `t0`/`end`/`pz` = horaires et pauses).
  - `S.dos` : dossiers `{id,n,col,ic,o,subs:[…]}`. `cy` sur un modèle = dossier parent (`'root'` = racine).
  - `S.acc` : accessoires ; `S.meas` : mesures `{id,d,w,f}` ; `S.goals` : objectifs ; `S.big3` ; `S.cfg` : réglages (`repo`, `token`, `path`, `theme`…) ; `S.sha` : SHA GitHub.
- `V` : vue courante `{p:'…', id?, …}`, sauvegardée dans `muscu_v1_view` avec le scroll.
- `TAB` : onglet actif (`'act'`, `'seances'`, `'prog'`).
- `FORM` : feuille ou pop-up ouverte (clé `FORM.k`) ; `ASK` : confirmation simple.

### Rendu
- `render()` → `renderNow()` → `draw()`. C'est un **re-rendu complet en `innerHTML`** de `#app` et `#dlg`. Le scroll, le focus et les animations sont restaurés à la main après chaque rendu.
- Les modales et feuilles sont générées par `formHtml()` selon `FORM.k`.
- Tous les événements passent par **délégation** sur `data-a=…` (action), avec `data-id`, `data-f`, `data-fm` et `data-c` pour les champs. Un grand `switch(d.a){case'…'}` traite les actions.
- **Il faut toujours échapper** le texte utilisateur avec `esc()`.

### Vues (`V.p`)
- `home` : écran principal avec la barre d'onglets **Activité / Séances / Progrès** (`tabbar()`).
- `edit` : édition d'un modèle ; `live` : séance en cours ; `det` : détail d'une séance réalisée ; `cfg` : réglages ; `all` : liste.
- Progrès : `pstat` (stats), `psl`/`psess` (mes séances), `pexo`/`pexd`/`rex` (exercices), `prec` (records), `pmes`/`pmall` (mesures), `pobj`/`pgoal` (objectifs), `pach` (succès), `pdet`.
- `PGD` fixe la profondeur de chaque page. `vtDir()` s'en sert pour choisir le sens de l'animation de transition.

### Logique métier utile
- `startFrom(id)` : crée une séance en direct depuis un modèle. `saveTpl()` : enregistre une séance comme modèle.
- `OPT(s)` : options de séance (unité `kg`/`lb`, repos 90 s, échauffement, sons, prévisualisation…).
- `CAT` : catalogue d'exercices (modes : guidée, poids libre, poulie, Smith ; réglages de machine ; accessoires).
- `MRX` : regex qui associent un nom d'exercice à un muscle (`MUS`) pour la carte du corps (`BD2` = tracés SVG du corps, ligne énorme : **ne pas y toucher**).
- Circuits : `normLive`, `cgStart`, `cgTick`, `cxCalc`, `hiGo`… L'état est dans `s.cg[groupe]`.
- Chrono de repos : `rest()`. Bips via WebAudio (`tone`, `bipTic`, `bipLong`) et vibration.
- `exHist()`, `recData()`, `achData()`, `stats()` : calculs des progrès et records.

## 4. Synchronisation GitHub

- Elle passe par l'API Contents (`api()`, `pull()`, `push()`, `sync()`), avec un token personnel saisi dans Réglages.
- La fusion se fait **par séance et par horodatage `u`** (le plus récent gagne). Pour les dossiers, c'est `dosU` qui décide.
- Le fichier poussé contient `seances` (sans les brouillons), `acc`, `dos`, `dosU`, plus les données hors séances listées dans `XK` (`meas`, `goals`, `cust`, `fav`, `exh`, `big3`, `mpin`) et leur horodatage `xU`.
- Ces données hors séances se synchronisent **en bloc** : `save()` met `xU` à jour dès que l'une d'elles change, et `mrgX()` garde le bloc le plus récent (même logique pour la synchro et l'import JSON). Une nouvelle donnée globale à synchroniser s'ajoute simplement dans `XK`.
- L’export JSON se fait par type (`expSheet`) : complet, séances d’une période, mesures et objectifs, ou mesures seules. La période des séances se choisit sur un calendrier (`expCal`). Un export de séances ne contient que `seances`. Un export de mesures porte `part:1` : à l’import, `mrgP()` ajoute ce qui manque sans rien remplacer (`mrgX()` remplacerait tout le bloc `XK`).
- `S.cfg` (token, thème) reste volontairement propre à chaque appareil.
- Il faut appeler `touch(obj)` (qui met à jour `u`) après chaque modification d'une séance, sinon la synchro risque d'écraser le changement.
- Le service worker **n'intercepte jamais** `api.github.com`.

## 5. Design

**L'ambiance** : une app mobile native, sobre, sportive, avec un **vert vif** comme accent. Elle s'inspire des apps iOS de fitness : grandes cartes arrondies, typographie condensée et grasse, feuilles qui montent du bas.

- **Thème** : clair, sombre ou auto (`cfg.theme`, attribut `data-theme` sur `<html>`, appliqué par `applyTheme()`).
- **Variables CSS** (dans `:root`) :
  - Clair : `--bg #f5f5f2`, `--card #fff`, `--ink #0b0b0a`, `--mut #6f6f6b`, `--line #e6e6e2`, `--acc #00c56a`, `--acc2 #00a157`, `--mint #c4ebd7`, `--red #e5484d`, `--bl #3b82f6`.
  - Sombre (vert-bleu très foncé) : `--bg #14201f`, `--card #1e2d2c`, `--ink #eef0ea`, `--mut #92a3a0`, `--line #34464a`, `--acc #1fd47f`, `--red #f06a6a`.
  - **Il faut toujours utiliser les variables** et ne jamais coder une couleur en dur pour le fond ou le texte.
- **Couleurs secondaires** : `COLS` (violet, menthe, bleu ciel, ambre, rose, rouge, lime, gris) pour les dossiers ; `STC` pour les types de séries. Violet `#8b6cf0` pour les PR, ambre `#f5a524` pour les succès, rouge pour les objectifs.
- **Typographie** :
  - Texte : `"Avenir Next","Trebuchet MS",system-ui`.
  - Titres et chiffres : `--fc` = `"Avenir Next Condensed","Arial Narrow"`, graisse 700 à 800, letter-spacing légèrement négatif.
  - Petits libellés en MAJUSCULES espacées, parfois en monospace.
- **Composants** :
  - Cartes (`.card`, `.ocard`), rayon de 10 à 22 px.
  - Gros boutons pilule (`.gbtn` vert plein, `.obtn` contour).
  - Feuilles du bas (`.sov` > `.sheet` avec poignée `.grab`), pop-ups centrés (`.dpop`).
  - Barre d'onglets fixe en bas, boutons ronds `.cbtn` (retour, options).
- **Icônes** : SVG maison en trait (`ICN`, rendus par `SI(nom,taille)`), stroke 1.8, bouts arrondis. **Il faut ajouter les nouvelles icônes dans `ICN`** plutôt que d'importer une librairie.
- **Animations** : transitions de pages latérales (`vtIn*`/`vtOut*`), feuilles (`shUp`/`shDown`), pop-ups (`popIn`/`popOut`). Elles doivent rester courtes et fluides.
- **Mobile** :
  - Largeur max 640 px. Prise en compte de `safe-area-inset`.
  - Champs en 16 px (pour éviter le zoom iOS). Zoom par pincement et double-tap désactivés.
  - `inputmode=numeric/decimal` sur les champs de chiffres.

## 6. Ton et langue

- **Toute l'interface est en français**, avec tutoiement (« Donne un nom à ta séance »).
- Il faut utiliser les apostrophes typographiques (’) et les guillemets « ».
- Les commentaires du code sont en français.

## 7. Règles de travail pour Claude

1. **Lire la zone concernée avant de modifier.** Le fichier est gros : il faut chercher par nom de fonction ou par `data-a`, sans tout relire.
2. **Faire des modifications chirurgicales.** Pas de refonte, pas de découpage en modules ni d'ajout de framework ou de build, sauf demande explicite.
3. **Garder la compatibilité des données.** Les données réelles sont dans `localStorage` et sur GitHub : un nouveau champ doit être optionnel (`S.x||[]`), et il ne faut jamais renommer ni supprimer un champ existant sans migration.
4. **Tester sur mobile** (vue iPhone), en thème clair **et** sombre.
5. **Gérer le cache.** Si on ajoute un fichier à mettre en cache, il faut l'ajouter dans `FILES` de `sw.js` et changer `CACHE` (`muscu-v2`…).
6. **Ne jamais committer de token GitHub.**
