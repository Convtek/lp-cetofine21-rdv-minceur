# Cétofine 21 · LP bilan minceur offert (aperçu Convtek)

Aperçu de relecture de la LP "bilan minceur offert", servi sur
**https://convtek.github.io/lp-cetofine21-bilan-minceur/** (GitHub Pages, branche `main`, racine).

- Build en **mode démo** : les créneaux sont simulés et un bandeau "Mode démo" est affiché. Aucun rendez-vous n'est réservé
- Page de campagne : `noindex, nofollow` et `robots.txt` en `Disallow: /`
- Canonique, og:url et og:image réécrits sur l'adresse github.io
- Pas de fichier `CNAME` : ne jamais en ajouter ici (le domaine lp.cetofine.com appartient au dépôt de la LP offre)
- GTM de la boutique non chargé (réservé aux domaines cetofine.com)

## Republier après une modification

Depuis `05-Exports/cetofine21-lead-bilan` :

```
npm run build:demo
```

puis copier le contenu de `dist/` ici sans `CNAME`, sans écraser `README.md` ni `.nojekyll`,
réécrire `https://lp.cetofine.com/bilan-minceur/` en `https://convtek.github.io/lp-cetofine21-bilan-minceur/` dans `index.html`,
puis commit et push sur `main`.
