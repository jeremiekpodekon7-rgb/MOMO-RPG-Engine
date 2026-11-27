# Étude Boruto Senki V10 — import initial

> Dossier d'étude isolé. Cette branche ne modifie pas `main`. Ce document décrit l'archive réellement inspectée et les limites constatées.

## Source examinée

- Archive de bibliothèque : `Boruto_Senki_V10_Offline_Workbench.zip`
- Taille : 31 540 174 octets (31,5 Mo)
- SHA-256 de l'archive : `4c0f3bf84337e022dca51d41097480139f06168bc546fa9af11e31a9503df3b6`
- Contenu : 117 entrées, 41 411 563 octets décompressés.
- Le ZIP est un workbench de reconstruction, **pas un APK installable**.

## Identification importante à ne pas confondre

Les métadonnées analysées dans le workbench identifient le binaire de référence comme suit :

- Package Android : `com.bandainamcoent.ninjaborutage_app`
- Version interne : `11.4.1`, code `962453`
- Unity : `2021.3.36f1`, IL2CPP, ARM64 et ARMv7
- Les ressources/identifiants indiquent **NARUTO X BORUTO NINJA VOLTAGE / NINJA BORUTAGE**.

L'appellation « Boruto Senki » est le nom de travail de cette étude ; elle ne doit pas être présentée comme le nom officiel du binaire Bandai Namco. L'APK de référence de 161,66 MiB n'est pas inclus dans le ZIP.

## État de l'extraction documenté

- Bundle UnityFS format 8 : 569 blocs et 45 nœuds.
- 433 blocs décompressés ; 136 blocs consécutifs (397–532) échouent à la décompression.
- 44 nœuds extraits intégralement ; le nœud `resources.assets.resS` (41 023 600 octets) a été écarté car il recoupe la zone illisible.
- Les nœuds `level0` à `level18` sont inventoriés.
- Les données sérialisées ne constituent pas des scènes Unity restaurées et éditables.

Indices de scènes présents dans les rapports :
- `level0` : titre et menu.
- `level1` : tutoriel.
- `level2` : village, quêtes et menus.
- `level3` : cartes/personnages et forteresse.
- `level4` : contrôleurs de combat et HUD.
- `level12` : indices de forteresse/GvG.
- `level13` : chargement de scènes.

Ces associations proviennent de chaînes et métadonnées extraites ; elles ne prouvent pas l'autonomie hors ligne des scènes.

## Modules présents dans le workbench

### UnityOverlay/Runtime/Offline
- sauvegarde locale versionnée et contrôlée par SHA-256 ;
- politique d'autorisation des fonctions hors ligne ;
- progression et catalogue de missions locales ;
- bootstrap de session invitée ;
- pont d'enregistrement du résultat de combat.

### UnityOverlay/Runtime/Optimization
- profil matériel ;
- qualité adaptative ;
- pool d'objets réutilisables ;
- chargement asynchrone de scènes.

### UnityOverlay/Tests/Editor
Tests NUnit pour la sauvegarde, la récupération et la politique hors ligne. Les tests sont présents mais n'ont pas été exécutés dans Unity.

### Tools
Outils d'inspection APK, d'extraction UnityFS en lecture seule et test du workbench.

## Vérification réellement exécutée

Commande : `python Tools/test_workbench.py`

Résultat : **PASS** — contrôles de cohérence du rapport UnityFS, présence des 19 nœuds de niveau, marqueurs de scènes/ressources, politique hors ligne et sanity checks.

Limite explicite : ce résultat n'est ni une compilation Unity, ni un build Android, ni un test sur appareil. Aucun APK modifié n'a été construit.

## Compatibilité avec MOMO-RPG-Engine

MOMO est actuellement un projet Android Java. Le workbench est un overlay Unity en C#. Il ne faut donc pas copier directement les scripts C# dans `app/src/main/java` : les environnements, API et cycles de vie sont différents.

Décision d'intégration :
1. Conserver l'étude Boruto dans un espace isolé `research/boruto-senki-v10/`.
2. Utiliser les rapports et contrats comme référence de conception.
3. Porter séparément vers Java les idées génériques et indépendantes : sauvegarde versionnée, politique hors ligne, catalogue de missions, profil matériel, pooling et chargement asynchrone.
4. Ne pas reprendre les assets, vidéos, textures, sons, personnages ou données sérialisées originaux dans le dépôt MOMO sans droits de redistribution vérifiés.
5. Ne jamais simuler les services en ligne, les achats, les comptes, les classements ou les droits premium.

## Bloqueurs avant une APK reconstruite

- projet Unity source autorisé absent (`Assets/`, `ProjectSettings/`, `Packages/manifest.json`, scripts et scènes sources) ;
- flux externe `resources.assets.resS` incomplet ;
- Unity Editor et toolchain Android non disponibles dans l'environnement d'étude ;
- tests EditMode Unity et tests appareil non exécutés.

La prochaine étape correcte est un audit des modules C# un par un, puis la définition d'équivalents Java propres pour MOMO, avec tests unitaires. Aucun résultat de performance ne doit être annoncé avant mesure sur appareils.

## Provenance et périmètre du dépôt

L'archive originale contient des données Unity sérialisées et des médias originaux. Pour éviter de republier des éléments du jeu qui ne sont pas nécessaires au code d'étude, ce premier commit importe le dossier d'analyse et les conclusions ; les binaires originaux Unity et les médias ne sont pas ajoutés à MOMO. Le ZIP source original reste dans la bibliothèque de l'utilisateur.

