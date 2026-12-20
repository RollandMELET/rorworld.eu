# rorworld.eu

> Fichier canonique pour tout agent (Claude Code, Codex, RC1, RC2). `CLAUDE.md` est un symlink vers ce fichier.

## Rôle

Site statique d'une page pour RoRworld SARL (conseil en passeport numérique de produit et en IA), publié sur GitHub Pages au domaine `rorworld.eu`. Il porte le logo, l'activité, le contact et les mentions légales. Le dossier `assets/` contient aussi l'image de signature mail.

## Arborescence

- `index.html` : la page unique, CSS inline, aucune dépendance.
- `assets/` : logos SVG (dont `logo-anime.svg`), favicons, image Open Graph `og.png`, `signature.png` (signature mail).
- `CNAME` : domaine `rorworld.eu`.
- `.nojekyll` : désactive Jekyll sur GitHub Pages.

## Commandes

Aucune : pas de build, pas de dépendance, pas de test.

```bash
open index.html     # aperçu local
git push origin main   # déploiement (GitHub Pages, branche main)
```

## Règles propres au dépôt

- Branche unique `main` : un push publie le site.
- Ne pas supprimer `CNAME` ni `.nojekyll`.
- Page sans cookie ni mesure d'audience : ne pas ajouter de traceur ni de script tiers (la mention légale du pied de page l'affirme).
- Les mentions légales du pied de page (capital, RCS, TVA, siège, hébergement) sont à modifier avec soin, elles ont valeur légale.
- `signature.png` est l'image de signature mail : fond blanc, 1200 px.

## Ajouter une analyse

1. Copier `analyses/_gabarit.html` vers `analyses/AAAA-MM-slug.html`. Remplacer TITRE, CHAPEAU et AAAA-MM-slug.
1bis. La mise en page des analyses (colonne de lecture, sommaire, figures numérotées) vit dans `assets/analyses/lecture.css`, liée par le gabarit : ne pas la recopier dans la page.
2. Mettre les visuels dans `assets/analyses/AAAA-MM-slug/` (SVG, et `entete-og.png` pour Open Graph). Chemins relatifs avec `../` dans la page.
3. Ajouter une carte (date, titre, chapeau, public, temps de lecture) en tête de `analyses/index.html`, et mettre à jour le bloc « Dernière analyse » de `index.html`.
4. Les pages analyses suivent la charte noir #110E08, très clair #F2F2F2, fluo #39FF14, polices du site (IBM Plex Sans, Literata, IBM Plex Mono). Les autres pages gardent la leur.
5. Une analyse non traduite porte la mention « Not available in English yet », sans hreflang EN.
6. Ne jamais publier d'aperçu, de capture ni de PDF de travail : le dépôt est public.
