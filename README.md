# Memo Projets

**Chacun a son carnet, sur son appareil.**

Une application web légère pour garder la trace de ses projets : où on en était, la prochaine étape, les décisions prises, les liens utiles et les coûts SaaS ou d’hébergement encore actifs.

👉 **Utiliser l’application : [yaprince-art.github.io/memo-projets](https://yaprince-art.github.io/memo-projets/)**

## Fonctionnalités

- Quatre dossiers : **En cours**, **En pause**, **Finalisé**, **Idées**.
- Pour chaque projet : une fiche de reprise à coller, sa date de dernière mise à jour et une liste de coûts.
- Des rubriques et des cartes de projet repliables, avec l’état choisi mémorisé dans le navigateur.
- Un récapitulatif du **total mensuel** des coûts actifs.
- Une alerte lorsque des projets en pause ou finalisés continuent de coûter de l’argent.

## Vos données restent sur votre appareil

Les fiches sont enregistrées dans le `localStorage` du navigateur : elles ne sont envoyées sur aucun serveur et ne sont pas publiées sur GitHub.

- **Chaque visiteur a son propre carnet**, séparé de celui des autres.
- **Chaque appareil et navigateur a son propre carnet** : les données saisies sur ordinateur ne sont pas synchronisées avec le téléphone.
- Effacer les données du navigateur ou utiliser une fenêtre de navigation privée peut faire perdre les fiches.

## Utilisation

### En ligne

Ouvrir [yaprince-art.github.io/memo-projets](https://yaprince-art.github.io/memo-projets/) depuis un ordinateur ou un téléphone. Sur mobile, le site peut être ajouté à l’écran d’accueil.

### Replier les rubriques et les projets

Cliquer sur le titre d’une rubrique ou sur l’en-tête d’un projet pour le replier ou le rouvrir. Les boutons **Tout replier** et **Tout déplier** agissent sur l’ensemble. Les cartes sont ouvertes par défaut ; ensuite, l’état choisi est mémorisé dans le navigateur.

### Hors ligne

Télécharger `index.html` et l’ouvrir dans un navigateur. L’application tient dans ce seul fichier, sans dépendance ni installation.

## Structure du dépôt

```
.
├── index.html   # L’application complète (HTML, CSS et JavaScript)
├── README.md
└── LICENSE      # Licence MIT
```

Le site est déployé automatiquement par GitHub Pages depuis la branche `main`, à la racine du dépôt.

## Licence

Projet distribué sous licence [MIT](LICENSE).
