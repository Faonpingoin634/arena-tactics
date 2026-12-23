# Arena Tactics

Jeu de stratégie en ligne de type auto-battler, dans un univers spatial, pour 3 à 6 joueurs.
Projet réalisé dans le cadre du titre professionnel (RNCP).

## Équipe

- Louka Avenia
- Rafael Miranda 
- Kevin Vigne 

## Technologies

- PHP, JavaScript et SASS, avec nos propres frameworks
- PostgreSQL

## Arborescence prévue

```
arena-tactics/
├── framework-php/     outils PHP réutilisables (routes, accès à la base)
├── framework-js/      outils JavaScript réutilisables (composants, requêtes)
├── framework-sass/    styles réutilisables (couleurs, boutons, grille)
├── app/               le jeu lui-même
│   ├── back/          règles du jeu, combats, enchères (PHP)
│   ├── front/         écrans du jeu (JavaScript et SASS)
│   └── database/      création des tables PostgreSQL
├── docs/              cahier des charges, schémas UML
└── tests/             tests automatiques
```

Les frameworks ne contiennent rien de propre au jeu : tout ce qui concerne Arena Tactics va dans `app/`.

## Contribuer

Les règles de travail Git sont dans [CONTRIBUTING.md](CONTRIBUTING.md).
