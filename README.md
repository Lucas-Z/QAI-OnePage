# Site vitrine QAI (one page)

Site d'une seule page, sans dépendance ni build : un seul fichier `index.html` (HTML, CSS et JavaScript inclus).

## Ce qu'il contient
- Accroche, problème, démo jouable, méthode en 4 étapes, offres (2 000 € / 4 000 € / 600 € HT par mois), profil, contact.
- **Démo jouable** : une mini-boutique simulée dans le navigateur. Le visiteur active un bug (ou une « version mystère »), lance l'agent, voit les 10 scénarios NR-01 à NR-10 s'exécuter en direct sur la boutique, puis reçoit un rapport avec captures et synthèse. Les scénarios et les bugs reprennent ceux du dépôt QAI-demo.
- **Formulaire de contact** : nom, entreprise, e-mail ou téléphone (au moins un), message, case d'accord RGPD.

## À compléter (repéré en orange pointillé sur la page)
1. Dans le script, en haut : `const CONTACT = { email: '', telephone: '', formEndpoint: '' };`
   - `email`, `telephone` : vos coordonnées affichées dans la section Contact.
   - `formEndpoint` : l'adresse d'un service de formulaire gratuit, par exemple Formspree (créer un formulaire, copier l'URL `https://formspree.io/f/xxxx`). Tant qu'il est vide, le formulaire n'envoie rien et le dit honnêtement au visiteur.
2. Dans le HTML : votre nom de famille (`[Nom]`, 3 endroits), le lien LinkedIn, et les mentions légales du pied de page (SIRET, adresse, hébergeur).
3. « QAI » est un nom de travail (repris du dépôt QAI-demo) : à remplacer si vous choisissez un autre nom de marque.

## Mettre en ligne gratuitement
- **GitHub Pages** : Settings > Pages > Source « Deploy from a branch » > `main` / racine. Le site sera sur `https://lucas-z.github.io/QAI-OnePage/`.
- Ou **Netlify** / **Vercel** : glisser le dossier, aucun réglage.

Note : dans l'aperçu Claude (artifact), les envois vers un service externe sont bloqués ; le formulaire ne fonctionnera qu'une fois le site hébergé.
