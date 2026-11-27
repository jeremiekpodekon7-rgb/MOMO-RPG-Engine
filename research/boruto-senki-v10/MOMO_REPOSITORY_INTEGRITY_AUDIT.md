# Audit d'intégrité du dépôt MOMO — branche d'étude

Date de contrôle : 2026-11-27  
Référence : branche `etude-boruto-senki`, commit parent initial `c68d7a4837f87ba0c7645db063be83f066b62685`.

## Résultat critique

L'arborescence Android visible sur GitHub présente des chemins anormaux : certains noms d'entrées contiennent un saut de ligne suivi du contenu Java lui-même. Exemple observé sous `app/src/main/java/com/momo/rpg/combat` : l'entrée commence par `BattleSystem.java\npackage com.momo.rpg.combat;...`. Le chemin complet est ensuite encodé dans l'URL de l'entrée. Le contenu n'est donc pas exposé à l'emplacement de fichier Java attendu.

Le même phénomène est visible pour `TileMap.java` et `Vector2.java`. Les chemins canoniques attendus renvoient 404 via l'API Contents, tandis que la liste du dossier révèle les noms anormaux. Il faut considérer ces fichiers comme non fiables pour un build tant que leur structure n'est pas réparée.

## Éléments de structure observés

À la racine, l'API Contents expose `LICENSE`, `README.md`, `app/` et le dossier de recherche ajouté. Dans les dossiers Java, les répertoires `combat/` et `core/` sont visibles, mais les entrées de source sont mal formées. Les fichiers de build Android attendus n'ont pas été confirmés dans l'arborescence consultée ; aucun build ne doit être déclaré fonctionnel sur la seule base du README.

## Conséquence pour l'intégration Boruto

Ne pas intégrer immédiatement le C# Unity dans `app/src/main/java`. Avant tout portage :
1. réparer la structure des fichiers Java sur une branche dédiée, en conservant une copie de preuve de l'arborescence actuelle ;
2. restaurer ou créer une configuration Android complète et vérifiable (Gradle wrapper, fichiers Gradle, manifeste, ressources et code source aux chemins corrects) ;
3. exécuter une compilation propre et les tests de base ;
4. seulement ensuite porter les services génériques du workbench Unity vers des classes Java testables.

## Plan de portage fonctionnel proposé

| Priorité | Fonction observée dans le Workbench Unity | Portage MOMO envisagé | Critère de validation |
|---|---|---|---|
| P0 | Sauvegarde versionnée + empreinte SHA-256 + secours | dépôt local de sauvegarde Java avec version de schéma | corruption détectée, récupération déterministe |
| P0 | Politique de fonctions hors ligne | règles explicites de disponibilité des fonctions | aucune fonction réseau annoncée disponible hors ligne |
| P1 | Catalogue local de missions | catalogue JSON validé et versionné | missions refusées si scène/données manquantes |
| P1 | Enregistrement des résultats de combat | événement de fin de combat + service de progression | résultats enregistrés une seule fois |
| P2 | Profil appareil et qualité adaptative | profils bas/moyen/haut basés sur mesures | stabilité thermique et FPS mesurés |
| P2 | Pool d'objets et chargement asynchrone | abstractions adaptées au renderer MOMO | pas de fuite, pas de réutilisation d'état périmé |

## État des vérifications

- Test Python du Workbench : PASS.
- Compilation C# Unity : non exécutée.
- Compilation Android MOMO : non vérifiée.
- Tests sur appareil : non exécutés.
- Intégrité des chemins source Java MOMO : anomalie confirmée par l'API GitHub Contents.

Ce rapport est un constat de structure, pas une conclusion sur l'origine de l'anomalie. Les modifications de réparation doivent rester isolées sur la branche d'étude.
