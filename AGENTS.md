# AGENTS.md

Application web React (Vite) qui convertit des durées en heures décimales, pour le calcul de paie, avec un tableau, des exemples, un outil de cumul et des pages d'aide (guide, méthode d'arrondi, FAQ). `README.md` est le gabarit Vite par défaut et ne décrit pas le projet : se fier à ce guide et au code.

## Où est quoi

| Chemin | Rôle |
|---|---|
| `src/main.jsx`, `src/App.jsx` | Point d'entrée et routes |
| `src/lib/conversion.js` | Calculs : durées en centièmes d'heure, arrondi, écarts vers 35 h |
| `src/lib/conversion.test.js` | Tests des calculs |
| `src/lib/site.js` | URL du site, date de mise à jour, liens de navigation |
| `src/components/` | Convertisseur, outil de cumul, mise en page, balises de page |
| `src/pages/` | Une page par route (accueil, guide, tableau, exemples, cumul, FAQ, méthode, mentions, confidentialité) |
| `src/data/faq.js` | Contenu de la FAQ |
| `public/` | Fichiers statiques : `sitemap.xml`, `robots.txt`, `ads.txt`, icônes |
| `vercel.json` | Réécriture de toutes les routes vers `index.html` |

## Vérifier un changement

- Tests des calculs : `node --test src/lib/` (fichiers `node:test`, pas de script npm dédié).
- Développement : `npm run dev`.
- Construction : `npm run build`, puis `npm run preview` pour voir le résultat.
- Lint : `eslint.config.js` est présent, mais aucun script npm ne le lance.
- Il n'y a pas de CI dans le dépôt.

## Règles du projet

- Les calculs se trouvent dans `src/lib/conversion.js` ; les tests associés sont dans `conversion.test.js`.
- La date de mise à jour affichée se change dans `src/lib/site.js` (`UPDATED`).
