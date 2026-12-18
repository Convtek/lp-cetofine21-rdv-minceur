# Cétofine 21 · LP bilan minceur offert (aperçu Convtek)

Aperçu de relecture de la LP "bilan minceur offert", servi sur
**https://convtek.github.io/lp-cetofine21-rdv-minceur/** (GitHub Pages, branche `main`, racine).

- Prise de rendez-vous : le Calendly du client (`bilan-minceur-cetofine21/gratuit`) est affiché dans la page (section `#reserver`), tous les boutons "Je réserve" y mènent par ancre. **Un rendez-vous pris ici est un vrai rendez-vous** dans l'agenda du client
- Page de campagne : `noindex, nofollow` et `robots.txt` en `Disallow: /`
- Canonique, og:url et og:image réécrits sur l'adresse github.io
- Pas de fichier `CNAME` : ne jamais en ajouter ici (le domaine lp.cetofine.com appartient au dépôt de la LP offre)
- GTM de la boutique non chargé (réservé aux domaines cetofine.com)

## Republier après une modification

Depuis `05-Exports/cetofine21-lead-bilan` :

```
npm run build
```

puis copier le contenu de `dist/` ici sans `CNAME`, sans écraser `README.md` ni `.nojekyll`,
réécrire `https://lp.cetofine.com/rdv-minceur/` en `https://convtek.github.io/lp-cetofine21-rdv-minceur/` dans `index.html`,
puis commit et push sur `main`.
