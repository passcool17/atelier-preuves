# L’atelier des preuves

Jeu web pour Camille (13 ans) : deviens le **Logic Theorist** (Newell, Shaw et Simon, 1956) et prouve 12 théorèmes des *Principia Mathematica* avec les 5 axiomes (plus 3 en niveau bonus : la double négation). Chaque preuve fait pousser une plante dans un jardin zen. On peut rejouer chaque preuve et défier la machine en nombre d’essais. Musique zen et petits sons, réglables.

**Jouer :** https://passcool17.github.io/atelier-preuves/

- HTML, CSS et modules JS, sans étape de build ; PWA installable (Samsung S20 FE visé).
- Moteur logique écrit de zéro. Inspiration : [dmoews/logic-theorist](https://github.com/dmoews/logic-theorist) (aucun code repris, ce dépôt n’a pas de licence).
- Axiomes et théorèmes : *Principia Mathematica*, Whitehead et Russell (domaine public).

```sh
npm test        # tests node (moteur, 15 preuves, défi, explications, sauvegarde + migration, son, version/SW)
npm run serve   # http://localhost:8893
```

Publication : GitHub Pages par GitHub Actions (`.github/workflows/pages.yml`) à chaque push sur `main`, après les tests. Pour forcer une mise à jour des téléphones, change la version au même endroit dans `js/version.js`, `CACHE` de `sw.js` et les `?v=` de `index.html` (un test vérifie qu’elles sont égales). Version actuelle : `atelier-v8`.

- Illustrations (jardin, plantes en 3 stades, intros, icônes) : bot Atelier assets, originales pour ce jeu (voir GAME.md, « Illustrations »).
- Musique : MusicGen (`facebook/musicgen-small`, poids CC BY-NC 4.0), voir GAME.md, « Ressources et licences ».

Voir [GAME.md](GAME.md) et [docs/PLAN.md](docs/PLAN.md).

## Liens entre les 3 applis de Camille (atelier-v6)

Les 3 applis (Atelier Logique, L’atelier des preuves, Logic Theorist · Camille) se répondent par 15 liens vérifiés, décrits dans `liens.json` (même fichier dans les 3 dépôts) :

- chaque lien porte une étiquette (fait historique établi, même contenu logique ou rapprochement pédagogique) et sa source ;
- un lien s’ouvre dans un tiroir du bas (glisser vers le bas pour fermer) avec la raison, la source et « Ouvrir dans … » ;
- liens profonds `#/<vue>/<élément>` avec `?de=&retour=` : une puce « ← Retour à … » reste visible à l’arrivée ;
- pied de page commun « Les 3 applis de Camille » ;
- `liens.json`, `js/liens.js` et `liens.css` sont dans le cache du service worker (hors ligne, aucune requête externe).

Tests : `node tests/liens.mjs` (tous les liens dans les deux sens, puce retour, sauvegarde intacte, glisser, clair/sombre) , `node tests/offline.mjs` (hors ligne) et `node tests/retour.mjs` (pastille de retour qui ne cache aucun contrôle, PL5 seulement après la preuve). Ils utilisent `playwright-core` et `/usr/bin/google-chrome`, avec un serveur statique sur le dossier parent des 3 dépôts (racine `http://127.0.0.1:38791/` par défaut, ou en argument : `node tests/liens.mjs https://passcool17.github.io/`).

Ajout sans changement de jeu : un lien vers un théorème ouvre une fiche en lecture seule ; un théorème pas encore prouvé ou verrouillé reste verrouillé et la sauvegarde atelier-preuves-v1 n’est jamais modifiée par un lien.

### Correctifs QA du 14 déc. 2026 (atelier-v7)

- La pastille « ← Retour à … » est maintenant dans une bande collée sous la barre du haut, dans le flux de la page : elle pousse le contenu et ne se pose plus sur un bouton (vérifié en portrait 412x915 et en paysage 915x412, avec elementFromPoint sur tous les contrôles, par tests/retour.mjs). L’élément visé arrive juste sous la bande.
- Le lien vers le même théorème dans Logic Theorist (PL5) reste caché tant que le théorème n’est pas prouvé (choix de Pascal, 14 déc. 2026) : il apparaît sur l’écran de réussite et sur la fiche d’un théorème prouvé.

### Correctifs du 14 déc. 2026, soir (atelier-v8)

- À l'arrivée d'un lien, l'élément visé est placé sous la barre du haut et la bande de retour d'après leur hauteur réelle (mesurée), puis revérifié à 0,45 s, 1 s et 1,8 s si la page bouge encore (sauf si l'utilisateur a déjà fait défiler).
- Service worker : il n'efface que ses propres anciens caches. Les très vieux service workers (avant les liens) effacent encore les caches des autres applis du site tant qu'ils ne sont pas remplacés ; la nouvelle version les remplace à la première visite (voir tests/old-sw.mjs).
- Arrivée sur le glossaire : c'est tout le bloc repliable, avec son titre « Glossaire », qui arrive sous la bande.
