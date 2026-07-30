---
name: financements-wallonie
description: >
  Pack régional Wallonie (Belgique) : les dispositifs de financement qu'une commune wallonne
  peut mobiliser pour une infrastructure de forêts comestibles — enveloppes déjà versées et
  leurs échéances, guichets permanents, appels à préparer, et surtout les dispositifs morts
  sur lesquels il ne faut pas compter. Contient aussi les seuils de marchés publics belges,
  le calendrier budgétaire communal, les vérifications qui ne se font que par courrier et
  leurs modèles, ainsi qu'une base de chiffrage. Complète le skill `analyse-territoriale`
  du plugin nova-core, qui porte la méthode. Invoquer pour toute question de subsides,
  droits de tirage, FERI, marchés publics ou budget d'une commune wallonne. NE PAS utiliser
  pour un autre pays ou une autre région — les dispositifs ne s'y appliquent pas.
---

# Financements — communes wallonnes

Pack régional pour la Wallonie. Lu par `analyse-territoriale` (plugin `nova-core`) en phase 2 et 3, ou directement pour une question de financement.

## État des lieux et fraîcheur

> **Données arrêtées au 25 juillet 2026.**

Établies lors d'un dossier communal réel, à partir des sources officielles wallonnes. Les dispositifs wallons connaissent des réformes fréquentes : **au-delà de six mois, revérifier avant de s'engager sur un chiffre**, et dire dans le livrable à quelle date remonte l'état des lieux.

Les données détaillées sont dans les fichiers voisins :

- `Dispositifs.md` — l'inventaire complet : enveloppes déjà versées, guichets permanents, appels à préparer, dispositifs morts, seuils de marchés publics, calendrier.
- `Courriers.md` — les modèles de vérification et le mandat.
- `Chiffrage.md` — la base tarifaire et les ordres de grandeur par prestation.

## Ce qu'il faut retenir en premier

L'argument d'entrée n'est pas « voilà ce que ça coûte », mais **« voilà ce que vous êtes en train de perdre »**.

Plusieurs enveloppes régionales sont **déjà versées** aux communes, non affectées ou sous-consommées, avec une échéance de dépense au **31 décembre 2027** et obligation de rembourser le solde non utilisé. Une commune qui l'ignore laisse expirer de l'argent qu'elle possède déjà. Le détail est dans `Dispositifs.md` § 1.

Second levier, moins spectaculaire mais décisif : **aucun guichet wallon ne finance « un jardin-forêt » en bloc**. Découper le chantier en lots — conception, plants, terrassement, équipements, entretien — permet d'affecter chaque lot au dispositif qui lui correspond, et de rester sous le seuil des 30 000 € qui évite toute procédure formelle.

## Les cinq vérifications

Aucune ne se trouve en ligne. Modèles de courriers dans `Courriers.md`.

| Question | Destinataire |
|---|---|
| Montant nominatif du FERI pour les tranches en cours | Directeur·rice financier·ère de la commune (circulaire régionale de novembre) |
| Solde du droit de tirage « plantation de ligneux indigènes » | `ligneux.indigenes@spw.wallonie.be` |
| Solde du droit de tirage PGRI « résilience », et régularisation possible | `pgri.inondations@spw.wallonie.be` |
| Appartenance aux 181 communes bénéficiaires de l'AP4 végétalisation | `nature.espacesverts@spw.wallonie.be` |
| Disponibilité d'un article 20 du Plan de cohésion sociale | La commune |

## Éligibilités déductibles de données publiques

| Donnée à trouver | Ce qu'elle détermine |
|---|---|
| Arrondissement | Fonds pour une Transition Juste — liste nominative fermée |
| Indice de ruralité | Développement rural (PCDR) et LEADER — seuil de 60 % |
| Population | Politique intégrée de la Ville — réservée aux villes de plus de 50 000 habitants |
| Contrat de Rivière | Partenaire naturel des aménagements hydrauliques |
| Convention des Maires / PAEDC | Atout d'éligibilité ailleurs, plus de financement propre |
| Ceinture alimentaire | Débouché du volet nourricier |

## Sources à consulter pour le profil de territoire

- Aléa d'inondation — `inondations.wallonie.be`
- Friches et sites pollués — fiches SPAQUE
- Terrils et intérêt biologique — `biodiversite.wallonie.be`
- Anciennes mines et instabilités — `geologie.wallonie.be`
- Projections climatiques — Plateforme wallonne pour le GIEC, portail de l'agriculture wallonne
- Recherche sur les sols dégradés — CRA-W et Gembloux Agro-Bio Tech (phyto-management)
- Contrats de Rivière, ceintures alimentaires — sites des structures concernées
- Plan stratégique, PV de conseil, budget — site de la commune

## Règle non négociable

Jamais une plantation sans le budget d'entretien qui va avec. Un jardin-forêt abandonné trois ans après sa création coûte plus cher qu'un jardin-forêt jamais planté : en argent, et en crédibilité politique.
