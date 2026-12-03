# Kemélo — site vitrine

Première version statique du site Kemélo, préparée pour Cloudflare Pages.

## Fichiers
- `index.html` : accueil, services, parcours client, FAQ
- `tarification.html` : tarifs en ligne et mobile
- `politique-annulation.html` : politique de retard et d'annulation
- `politique-confidentialite.html` : politique de confidentialité
- `assets/style.css` : identité visuelle responsive
- `assets/script.js` : menu mobile
- `robots.txt` et `sitemap.xml` : bases SEO

## Déploiement Cloudflare Pages
Créer un projet Pages connecté au dépôt GitHub `kemelo-site`.
- Framework preset : None
- Build command : laisser vide
- Build output directory : `/` (ou `.` selon l'interface)

Ne connecter le domaine kemelo.ca qu'après validation de l'aperçu `pages.dev`.

## À compléter avant mise en production
- Remplacer le bloc portrait par la photo originale.
- Intégrer le logo officiel Kemélo (fichier vectoriel ou PNG transparent).
- Ajouter le lien exact vers les avis Google.
- Vérifier le rendu final des pages et le comportement des formulaires Jotform.
- Vérifier les redirections d'anciennes URL et le SEO avant bascule DNS.

Les deux formulaires Jotform sont déjà intégrés aux boutons de réservation.
