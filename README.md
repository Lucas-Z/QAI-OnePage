# Site vitrine Q-AI (one page)

*Q-AI : Quality with AI.*

Site d'une seule page, sans dépendance ni build : un fichier `index.html` (HTML, CSS et JavaScript inclus) et trois images.

## Ce qu'il contient
- Accroche avec verdict, engagements, problème, démo jouable, exemple de rapport, parcours couverts, méthode, comparaison, rôle de l'IA, tarifs, publics, questions, profil, contact.
- **Tarifs** (validés le 22/12/2026) : audit seul 990 €, Essentiel 3 490 € puis 790 €/mois, Standard 6 490 € puis 1 490 €/mois, sur mesure dès 9 900 € puis 2 290 €/mois. Offre des trois premiers clients : 1 490 € puis 790 €/mois. À retirer de la page quand les trois places sont prises.
- **Images** : `images/`, photo du profil (`lucas-zarka.webp`, portrait 4:5) et captures du rapport d'exemple du dépôt QAI-demo (`exemples-rapports/`).
- **Démo jouable** : une mini-boutique simulée dans le navigateur. Le visiteur active un bug (ou une « version mystère »), lance l'agent, voit les 10 scénarios NR-01 à NR-10 s'exécuter en direct sur la boutique, puis reçoit un rapport avec captures et synthèse. Les scénarios et les bugs reprennent ceux du dépôt QAI-demo.
- **Formulaire de contact** : nom, entreprise, e-mail ou téléphone (au moins un), message, case d'accord RGPD.

- **Charte graphique** (validée le 30/12/2026) : fond blanc, prune `#400A53` (textes, fonds sombres), framboise `#F21155` (échecs, accents), bleu `#4393FA` (boutons, réussites). Texte blanc sur framboise ou bleu : gros textes seulement. Les couleurs sont en variables CSS en haut de `index.html` ; le logo et l'icône d'onglet y sont inclus en SVG.

## À compléter
1. Dans le script, en haut : `const CONTACT = { email: '', telephone: '', formEndpoint: '' };`
   - `email`, `telephone` : renseignés (lucas.zarka@icloud.com, 06.83.14.99.36).
   - `formEndpoint` : branché sur Formspree (https://formspree.io/f/mqpbeyeo). Les demandes arrivent dans le tableau de bord Formspree et par e-mail.
2. Dans le HTML : les mentions légales du pied de page (statut, SIRET, adresse) dès l'immatriculation. La page indique pour l'instant « entreprise en cours de création ».
3. Le nom de marque est « Q-AI » (Quality with AI). Le dépôt garde son nom `QAI-OnePage` ; le nom de domaine reste à choisir.

## Mettre en ligne gratuitement
- **GitHub Pages** : Settings > Pages > Source « Deploy from a branch » > `main` / racine. Le site sera sur `https://lucas-z.github.io/QAI-OnePage/`.
- Ou **Netlify** / **Vercel** : glisser le dossier, aucun réglage.

Note : dans l'aperçu Claude (artifact), les envois vers un service externe sont bloqués ; le formulaire ne fonctionnera qu'une fois le site hébergé.
