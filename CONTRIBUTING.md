# Contribuer

Deux façons d'aider, par ordre d'utilité décroissante.

## 1. Corriger un dispositif qui a changé

La contribution la plus précieuse. Un taux qui bouge, un appel qui ferme, une échéance qui glisse — et tout un budget communal repose sur du faux.

Ouvrez une issue avec le nom du dispositif, ce qui a changé et **la source officielle**. Ou directement une pull request sur le `Dispositifs.md` concerné, en pensant à remonter la date d'arrêt en tête de fichier.

## 2. Ajouter un pack régional

C'est ce pour quoi ce dépôt existe. Un pack régional rend la méthode utilisable dans un nouveau territoire.

### Structure

```
plugins/nova-<region>/
├─ .claude-plugin/plugin.json
└─ skills/financements-<region>/
   ├─ SKILL.md        ← la synthèse : ce qu'il faut retenir en premier
   ├─ Dispositifs.md  ← l'inventaire complet
   ├─ Courriers.md    ← les modèles de vérification
   └─ Chiffrage.md    ← optionnel : base tarifaire locale
```

Puis ajoutez une entrée dans `.claude-plugin/marketplace.json`.

Nommez le skill `financements-<region>` : le noyau le cherche sous cette forme.

### Le contrat de données

`analyse-territoriale` s'attend à trouver ces rubriques. Gardez-les, même vides — une rubrique vide est une information.

**1. Date d'arrêt.** En tête de `Dispositifs.md`, visible. À quelle date les données ont été vérifiées, et l'invitation à revérifier au-delà de six mois.

**2. L'argent déjà versé.** Les enveloppes attribuées sans démarche, non affectées ou sous-consommées, avec leur échéance de dépense et le sort du solde non utilisé. C'est presque toujours le gisement le plus intéressant et le moins connu.

**3. Les guichets permanents.** Ce qui est ouvert en continu : taux, plafonds, conditions, délais de demande, engagements de durée.

**4. Les appels à préparer.** Montant, taux d'intervention, période de dépôt, et ce qui les rend gagnables.

**5. Ce sur quoi il ne faut pas compter.** Les dispositifs morts, suspendus ou fermés à certaines catégories de communes, avec la raison. **Cette rubrique n'est pas facultative.** C'est elle qui rend le reste crédible, et elle évite qu'on bâtisse un budget sur du sable.

**6. Marchés publics.** Les seuils qui déterminent la procédure, et la façon de découper un chantier pour rester sous le plus bas. Distinguez ce qui relève de l'investissement de ce qui relève du fonctionnement récurrent.

**7. Calendrier.** Quand se prépare et se vote le budget local, les fenêtres de dépôt des appels, et la saison de plantation. La contrainte végétale est souvent la plus têtue : une décision qui glisse de trois mois peut reporter un chantier d'un an.

**8. Les vérifications par courrier.** Ce qui n'est publié nulle part — montants nominatifs, soldes, appartenance à des listes fermées — avec le destinataire de chaque question. Fournissez les modèles dans `Courriers.md`, et prévoyez un mandat : les administrations répondent généralement à la collectivité, pas à un tiers.

**9. Éligibilités déductibles.** Les données publiques qui ouvrent ou ferment un dispositif : appartenance administrative, population, classement rural ou urbain, adhésion à des structures intercommunales.

**10. Sources.** Où chercher le profil de territoire : portails d'aléa d'inondation, inventaires de friches, données climatiques, structures de gestion de l'eau, stratégies alimentaires.

### Trois règles d'écriture

**Ne publiez que du vérifié.** Chaque affirmation porte sa source. Si vous n'avez pas pu vérifier, écrivez-le — « à confirmer » est une information utile, une approximation présentée comme un fait ne l'est pas.

**Distinguez le nominatif du moyen.** Une moyenne régionale n'est pas un montant communal. Cette confusion est la faute la plus fréquente et la plus coûteuse.

**Écrivez pour un exécutif local.** La question n'est jamais « combien ça coûte », mais « sur quelle ligne ». Un dispositif décrit sans dire quel service le porte est à moitié inutile.

## Style

Français ou anglais, au choix — le pack régional peut être dans la langue de sa région.

Un paragraphe tient sur une seule ligne, quelle que soit sa longueur : pas d'enroulement dur du markdown. Le retour à la ligne appartient à l'outil qui affiche, pas au fichier. Exceptions où la coupure est signifiante : tableaux, blocs de code, listes.

Pas de titre terminé par un point.

## Tester avant de proposer

```
/plugin marketplace add ./nova-skills
/plugin install nova-<region>@nova-skills
/reload-plugins
```

Puis demandez à Claude d'analyser une commune de votre région, et vérifiez qu'il trouve bien votre pack, qu'il ne confond pas déduit et vérifié, et qu'il n'invente aucun montant.
