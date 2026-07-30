---
name: analyse-territoriale
description: >
  Analyse une commune ou une collectivité locale en vue d'y implanter une infrastructure
  de forêts comestibles : profil de vulnérabilité du territoire (eau, chaleur, sols,
  alimentation), grille d'éligibilité aux financements publics, et identification de ce
  qui ne se vérifie que par courrier. Produit une note de territoire et un pack de
  vérification. La méthode est indépendante du pays ; les dispositifs de financement, les
  seuils de marchés publics et le calendrier budgétaire viennent d'un pack régional
  installé à côté (skill nommé `financements-<région>`). Invoquer en langage naturel :
  « analyse la commune de X », « quelles enveloppes pour Y », « prépare la rencontre avec
  la commune de Z », « on a une demande entrante de W ». NE PAS utiliser pour un projet de
  particulier, d'entreprise ou d'agriculteur — ce skill ne s'adresse qu'aux collectivités.
---

# Analyse territoriale — la méthode Nova

## Objectif

Transformer un **nom de commune** en un dossier exploitable en réunion : ce que son territoire réclame, ce qu'elle peut encore financer, et ce qu'il reste à lui demander.

Ce skill porte la méthode. Il ne connaît aucun dispositif de financement par lui-même — ceux-ci vivent dans un **pack régional**.

## Trouver le pack régional

Avant toute chose, chercher parmi les skills disponibles un pack nommé `financements-<région>` (par exemple `financements-wallonie`). Le lire intégralement : il fournit les dispositifs, leurs échéances, les seuils de marchés publics, le calendrier budgétaire local et les courriers de vérification.

**Si aucun pack ne correspond au territoire analysé**, le dire franchement à l'utilisateur avant de commencer, puis fonctionner en mode dégradé : les phases 1 et 3 restent valables, la phase 2 devient une recherche web à mener de zéro, dont les résultats ne doivent pas être présentés avec le même degré de certitude. Proposer alors d'en faire un nouveau pack régional — c'est ainsi que le catalogue s'étend.

## Le partage qui structure tout

Trois catégories à ne jamais confondre, et à baliser explicitement dans chaque livrable :

- **Vérifié** — lu sur une source publique citable, avec son URL.
- **Déduit** — obtenu en appliquant une règle connue à une donnée publique (l'arrondissement détermine l'éligibilité, l'indice de ruralité ouvre ou ferme un dispositif). Fiable, mais c'est un raisonnement, pas une lecture.
- **À vérifier** — les montants nominatifs et les soldes, qui ne sont publiés nulle part et s'obtiennent par courrier. Jamais estimés, jamais inventés.

Un chiffre de la troisième catégorie présenté comme acquis fait perdre le dossier. C'est la seule faute vraiment grave de ce skill.

## Phase 1 — La note de territoire

Recherche web. Lire le territoire sous quatre angles, chacun relié à une fonction de l'infrastructure.

**L'eau — absorber.** Position dans le bassin versant. Une commune en tête de bassin subit le ruissellement et la crue éclair, pas le débordement : l'argumentaire et les dispositifs mobilisables en changent entièrement. Chercher l'aléa d'inondation, l'historique des crues, les structures de gestion de l'eau auxquelles la commune adhère, les épisodes de sécheresse et l'état des cours d'eau naissants.

**La chaleur — absorber aussi.** Minéralisation du centre, âge et qualité du bâti, structure de la population — âge, précarité. Les vagues de chaleur tuent davantage que les inondations, et c'est le poste le plus sous-traité des plans climat communaux : donc celui où l'on apporte le plus.

**Les sols — régénérer.** Passé industriel ou minier, friches recensées, pollutions documentées, instabilités résiduelles, intérêt biologique éventuel des terrains dégradés. Distinguer nettement ce qui relève du phyto-management de ce qui pourrait devenir comestible — et ne jamais promettre le second sans analyses de sol.

**L'alimentation — nourrir.** Stratégies alimentaires territoriales, ceintures alimentaires, projets de relocalisation, tissu associatif, écoles.

S'y ajoute la **capacité à faire — élever** : filières de formation et d'insertion existantes, structures d'économie sociale, niveau de qualification de la population. Une infrastructure vivante exige des compétences pendant des décennies ; une commune peut les créer chez elle plutôt que les importer, ce qui transforme une dépense environnementale en politique d'insertion.

Enfin la **gouvernance** : composition de l'exécutif, qui porte l'environnement dans ses attributions, et surtout les documents déjà publiés — plan stratégique, procès-verbaux du conseil, budget. On y lit leurs intentions, et parfois des lignes déjà votées. Arriver en réunion en connaissant leur plan mieux qu'eux change la conversation.

## Phase 2 — La grille d'éligibilité

Appliquer le pack régional à la commune. Beaucoup d'éligibilités se déduisent de données publiques : appartenance administrative, taille de population, classement rural ou urbain, adhésion à des structures intercommunales.

Sortie en trois colonnes — **ouvert**, **fermé** (avec la raison en une ligne), **à vérifier**.

La colonne « fermé » n'est pas du remplissage. Dire à une collectivité ce sur quoi elle ne doit pas compter est ce qui rend le reste crédible : c'est le signe qu'on a cherché pour de bon, et ça évite de bâtir un budget sur du sable.

## Phase 3 — Le pack de vérification

Les questions dont la réponse ne vit sur aucun site web — soldes, montants nominatifs, appartenance à des listes non publiées. Le pack régional les liste avec leurs destinataires et fournit les courriers.

**Le point de friction, à traiter d'emblée.** Une administration répond généralement à la collectivité, pas à un tiers. Deux voies : la commune écrit elle-même et transmet les réponses, ou elle mandate l'intervenant en quelques lignes. Proposer le mandat dès le premier échange — le découvrir au premier refus fait perdre deux semaines dans un calendrier budgétaire qui n'en a pas.

## Livrables

- `note-territoire.md` — phases 1 et 2 : la lecture du territoire et la grille d'éligibilité.
- `verifications.md` — les questions ouvertes, leur statut, les réponses au fur et à mesure.
- `courriers/` — un fichier par destinataire, prêt à envoyer.

## Le cadre conceptuel : une infrastructure, pas un espace vert

À porter dans tous les livrables, parce que c'est ce qui déplace la conversation.

Une forêt comestible traitée comme un **aménagement paysager** se dispute un budget d'espaces verts étroit. Traitée comme une **infrastructure communale** — au même titre qu'un réseau d'égouttage, une voirie ou une école — elle se planifie, se budgète, s'entretient, et rend des services mesurables. Elle va chercher l'argent de l'eau, de la cohésion sociale, de la formation, du patrimoine.

La différence tient en une phrase : là où les infrastructures grises se déprécient dès leur mise en service, une infrastructure vivante prend de la valeur chaque année.

## Règles critiques

- **Jamais un montant nominatif sans source.** Une moyenne régionale n'est pas un montant communal.
- **Toujours dater** l'état des lieux des dispositifs, et nommer la date d'arrêt du pack régional utilisé.
- **Citer les URL** de tout ce qui est vérifié. Un dossier sans sources ne survit pas à la première contestation en conseil.
- **Jamais une plantation sans le budget d'entretien qui va avec.** Un jardin-forêt abandonné trois ans après sa création coûte plus cher qu'un jardin-forêt jamais planté : en argent, et en crédibilité politique.
- **Ne jamais promettre une production comestible** sur un sol au passé industriel avant analyses.
- **Écrire pour un exécutif**, pas pour un service technique : la question n'est pas « combien ça coûte » mais « sur quelle ligne ».
- Un paragraphe tient sur une ligne — pas d'enroulement dur du markdown.

## Hors scope

Les projets de particuliers, d'entreprises et d'agriculteurs. Le montage juridique des marchés publics — on cale les montants sous les seuils, on ne rédige pas les cahiers des charges. Et toute promesse de subvention : ce skill identifie et vérifie, il ne garantit rien.
