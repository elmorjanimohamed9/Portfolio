# Projet
Portfolio de Mohamed El Morjani, Développeur Full-Stack Web & Mobile basé à Rabat.
Site statique (HTML, CSS, JS vanilla), en ligne sur Vercel : elmorjanimohamed.vercel.app.
Il doit rester cohérent avec son LinkedIn et son GitHub : les recruteurs le comparent.

# Commandes
Pas de package.json, pas de build, pas de lint : il n'y a rien à installer ni à compiler.
- Lancer en local : ouvrir `index.html`, ou Live Server de VS Code (port 5502, voir `.vscode/settings.json`).
- Test rapide d'un JS : `node --check assets/js/i18n.js`.
- Les PR n'ont que 2 contrôles automatiques ; les aperçus Vercel demandent un compte.

# Structure
- `index.html` : toute la page (À propos, Parcours, Projets, Contact), écrite en français.
- `assets/js/i18n.js` : bascule FR/EN. Dictionnaires : `EN` (textes), `ALTS_EN` (alt des images),
  `PLACEHOLDERS`, `PROJECT_DESC_EN` (descriptions des modales, clé = titre du projet),
  `TOASTS_EN`, `META_EN` (title et descriptions SEO).
- `assets/js/script.js` : navigation par onglets, thème, modale des projets, formulaire.
- `assets/css/style.css` : tout le style, fichier unique.
- `assets/images/` : photo, `og-card.jpg` (1200×630, partage), logos et captures de projets.

# Règles
- Le HTML est écrit en français ; `i18n.js` associe le innerHTML français EXACT (espaces
  réduits) de chaque élément à sa version anglaise. Tout nouveau texte visible doit avoir
  sa traduction dans `i18n.js`, sinon il reste en français ou affiche « undefined ».
- Un texte qui change dans le HTML doit changer à l'identique dans la clé de `i18n.js`.
- Ne pas modifier le design existant : réutiliser les classes CSS déjà en place.
- Dates au format MM/YYYY (ex. 05/2025).
- Titre : « Développeur Full-Stack Web & Mobile », basé à Rabat.
- Ne pas présenter Mohamed comme « Tech Lead ».
- Ne rien inventer (chiffre, expérience, compétence) : en cas de doute, demander.
- Écriture exacte de l'employeur : « Jump iT ».
- Pas de bouton ni de fichier CV sur le site.

# Avant chaque PR
- Vérifier le rendu dans les deux langues (bouton EN/FR), onglet Parcours et modales de projets.
- Chercher les « undefined » à l'écran et vérifier que chaque nouveau texte est traduit.
- Une branche et une PR par sujet ; ne jamais fusionner soi-même.
- Aucune mention de Claude Code ni lien de session dans les descriptions de PR,
  et pas de trailer `Co-Authored-By` dans les commits.
