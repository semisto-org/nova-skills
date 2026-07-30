# Nova Skills

Les skills de **Nova**, l'agent IA de [Semisto](https://www.semisto.org) — l'association qui travaille à transformer l'Europe en forêts comestibles.

Ce dépôt est un *marketplace* de plugins [Claude Code](https://code.claude.com/docs). Il rassemble ce que nous avons appris à faire faire à une IA pour concevoir, financer et implanter des forêts comestibles à l'échelle d'un territoire — et le publie pour que d'autres puissent s'en servir, le corriger et l'étendre à leur région.

## Installation

```
/plugin marketplace add semisto-org/nova-skills
/plugin install nova-core@nova-skills
/plugin install nova-wallonie@nova-skills
/reload-plugins
```

Installez **nova-core** plus le pack de votre région. Sans pack régional, le noyau fonctionne quand même, mais il devra chercher les dispositifs de financement lui-même, sans la fiabilité d'un travail vérifié.

## Ce que contient le catalogue

| Plugin | Portée | Contenu |
|---|---|---|
| **nova-core** | Universelle | `analyse-territoriale` — lire un territoire par ses quatre fonctions (absorber, régénérer, nourrir, élever), établir une grille d'éligibilité, produire une note et un pack de vérification |
| **nova-wallonie** | Wallonie (Belgique) | `financements-wallonie` — dispositifs mobilisables par une commune, seuils de marchés publics, calendrier budgétaire, courriers de vérification, base de chiffrage |

Deux natures de savoir, délibérément séparées. La **méthode** vaut partout : on lit un territoire de la même façon en Wallonie et en Bretagne. Les **dispositifs de financement** ne survivent pas au passage d'une frontière — ils changent de nom, de taux et d'échéance. Mélanger les deux rendrait le tout inutilisable ailleurs.

## L'idée derrière

Une commune qui veut végétaliser sérieusement se heurte rarement au manque d'argent. Elle se heurte au fait que l'argent existe sous une dizaine de formes, sur des lignes budgétaires différentes, avec des échéances que personne ne surveille — et qu'aucun guichet ne finance « un jardin-forêt » en bloc.

Le travail que fait Nova est celui-là : relier un territoire à ses vulnérabilités, ses vulnérabilités aux dispositifs qui les couvrent, et les dispositifs au calendrier qui décide de tout. En Wallonie, ce travail a fait apparaître des enveloppes déjà versées aux communes, non consommées, dont le solde devra être remboursé fin 2027.

Nous publions la méthode et les données parce que la barrière n'est pas le savoir — c'est de faire le travail. Autant qu'il ne soit fait qu'une fois par région.

## Ajouter votre région

C'est le but du dépôt. Un pack régional est un plugin qui expose les mêmes rubriques que `nova-wallonie` : enveloppes déjà versées et leurs échéances, guichets permanents, appels à préparer, dispositifs morts, seuils de marchés publics, calendrier budgétaire, et les vérifications qui ne se font que par courrier.

Voir [CONTRIBUTING.md](CONTRIBUTING.md) pour le gabarit et la marche à suivre.

## Fraîcheur des données

Chaque pack régional porte une **date d'arrêt** en tête de son inventaire. Un catalogue de financements qui périme en silence est pire qu'inexistant : quelqu'un bâtira un budget sur une ligne morte.

Si vous constatez qu'un dispositif a changé, ouvrez une issue ou une pull request — c'est la contribution la plus utile qu'on puisse faire à ce dépôt.

## Avertissement

Ces skills identifient et documentent des dispositifs publics. Ils ne garantissent aucun financement, ne remplacent pas une vérification auprès de l'administration compétente, et ne constituent ni un conseil juridique ni un conseil fiscal. Les montants nominatifs et les soldes ne sont jamais publiés en ligne : ils se demandent, et c'est précisément ce que le pack de vérification sert à faire.

## Licence

[MIT](LICENSE) — reprenez, adaptez, redistribuez.
