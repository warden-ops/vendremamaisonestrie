# Structure des articles

- Convention : un article = `/questions/<slug>/index.html`. Slug sans année.
- Gabarit à copier : `villes/magog/index.html` (chrome interne : head, polices, header, nav, footer, CTA). Les pages actuelles sous `/questions/` suivent déjà ce chrome.
- Index à mettre à jour : `questions/index.html`, plus le lien d'accueil vers `/questions/`.
- Sitemap : `sitemap.xml`.
- `llms.txt` : absent.
- Langue : `html lang="fr-CA"`. L'accueil a `hreflang="fr-CA"` vers lui-même. Pas de chemin `/en/`. Pas de sélecteur de langue.
- Pas de blogue. Pas d'analytics ni de GTM sur les pages internes.
