# Site vitrine Q-AI (one page)

*Q-AI : Quality with AI.*

Site d'une seule page, sans dépendance ni build : un seul fichier `index.html` (HTML, CSS et JavaScript inclus).

## Ce qu'il contient
- Accroche, problème, démo jouable, méthode en 4 étapes, offres (2 000 € / 4 000 € / 600 € HT par mois), profil, contact.
- **Démo jouable** : une mini-boutique simulée dans le navigateur. Le visiteur active un bug (ou une « version mystère »), lance l'agent, voit les 10 scénarios NR-01 à NR-10 s'exécuter en direct sur la boutique, puis reçoit un rapport avec captures et synthèse. Les scénarios et les bugs reprennent ceux du dépôt QAI-demo.
- **Formulaire de contact** : nom, entreprise, e-mail ou téléphone (au moins un), message, case d'accord RGPD.

## À compléter (repéré en orange pointillé sur la page)
1. Dans le script, en haut : `const CONTACT = { email: '', telephone: '', formEndpoint: '' };`
   - `email`, `telephone` : renseignés (contact@qai.com, 06.83.14.99.36).
   - `formEndpoint` : branché sur Formspree (https://formspree.io/f/mqpbeyeo). Les demandes arrivent dans le tableau de bord Formspree et par e-mail.
2. Dans le HTML : les mentions légales du pied de page (SIRET, adresse). Nom et LinkedIn sont renseignés.
3. Le nom de marque est « Q-AI » (Quality with AI). Le dépôt garde son nom `QAI-OnePage` ; le nom de domaine reste à choisir.

## Mettre en ligne gratuitement
- **GitHub Pages** : Settings > Pages > Source « Deploy from a branch » > `main` / racine. Le site sera sur `https://lucas-z.github.io/QAI-OnePage/`.
- Ou **Netlify** / **Vercel** : glisser le dossier, aucun réglage.

Note : dans l'aperçu Claude (artifact), les envois vers un service externe sont bloqués ; le formulaire ne fonctionnera qu'une fois le site hébergé.
