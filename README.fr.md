# DAO Quick Saves

Un plugin pour **Dragon Age: Origins** qui garde plusieurs sauvegardes rapides et sauvegarde automatiquement la première fois que l'on entre dans une zone.

- **Sauvegardes rapides en rotation.** Chaque F5 est conservé dans un anneau de sauvegardes (5 par défaut, jusqu'à 20). La plus ancienne est remplacée. F9 recharge la plus récente, comme le jeu le fait pour n'importe quelle sauvegarde.
- **Sauvegardes de première visite.** La première fois qu'un personnage entre dans une zone, la partie est sauvegardée dans un autre anneau (100 par défaut, jusqu'à 100), nommé `Zone <n> <nom de la zone>`. Ni l'autosauvegarde du jeu ni tes sauvegardes rapides ne les écrasent.
- **Sauvegardes périodiques (facultatives).** Toutes les 5, 10, 15 ou 20 minutes de jeu dans le monde, la partie est sauvegardée dans un troisième anneau, nommé `Timed <n>`. Désactivées par défaut ; 5 sont conservées par défaut, jusqu'à 50.
- **Réglages dans le jeu.** Une section « DAO Quick Saves » dans les options, avec un bouton « Reset DAO Quick Saves ». Elle apparaît dans la fenêtre « Plugin Settings » si tu utilises ce mod, et sinon dans l'onglet Online de l'écran Options.
- **Réglages dans un fichier.** `daoquicksave.ini`, à côté de la DLL du plugin.

## Prérequis

- **DAOLib**, installé dans le dossier du jeu : <https://github.com/Whocares66-Dev/DAOLib/releases> (suis ses instructions d'installation). Il fonctionne avec la version 1.05.13263.0 du jeu de GOG, EA et Steam.
- Facultatif : une fenêtre « Plugin Settings » pour les plugins DAOLib (Nexus Mods, Dragon Age: Origins, mod 7114). Ce plugin déclare ses réglages de la façon standard, donc la fenêtre les reprend toute seule.

## Installation

Extrais le zip dans le dossier du jeu, de façon que la DLL se retrouve dans :

```
bin_ship\daolib\plugins\daoquicksaves\daoquicksaves.dll
```

Le plugin écrit `daoquicksave.ini` à côté au premier lancement du jeu.

Pour le désinstaller, supprime le dossier `daoquicksaves`. Tes sauvegardes restent : celles que ce plugin a faites sont des sauvegardes manuelles ordinaires, que tu peux supprimer depuis l'écran Charger.

## Fonctionnement

- **F5.** Le plugin prend la demande de sauvegarde rapide du jeu et fait à la place une seule sauvegarde dans l'anneau : une sauvegarde, un message à l'écran. L'emplacement `QuickSave_1` du jeu n'est plus mis à jour tant que l'option est active, et il l'est de nouveau quand tu la désactives.
- **Quelles sauvegardes.** Ce sont des sauvegardes manuelles, dans des emplacements réservés en haut de la liste : de 331 à 380 pour les sauvegardes périodiques, de 381 à 400 pour les sauvegardes rapides, de 401 à 500 pour celles de zone. Changer un nombre dans les réglages ne déplace jamais une sauvegarde existante.
- **Première visite.** La liste des zones vues par un personnage est conservée dans chaque sauvegarde, donc charger une ancienne sauvegarde remet la liste comme elle était à ce moment-là. Charger une sauvegarde n'est pas une première visite. Aucune sauvegarde n'est faite en combat ni pendant une cinématique : le plugin réessaie un instant plus tard.
- **Sauvegardes périodiques.** Le temps ne compte que quand tu joues dans le monde : pas dans les menus, les conversations, les cinématiques ni les écrans de chargement. Si l'intervalle se termine pendant un combat, la sauvegarde est faite dès que le jeu l'autorise. Toute sauvegarde de ce plugin remet l'intervalle à zéro, et une sauvegarde de première visite passe en premier si les deux sont dues.
- **Noms.** Les sauvegardes s'appellent `Quick <n>`, `Zone <n> <nom de la zone>` et `Timed <n>`, avec un numéro qui monte, ce qui permet de retrouver la plus récente. Le nom de zone est celui que donne le jeu, dans la langue du jeu.

## Réglages

Dans le jeu, ou dans `daoquicksave.ini` :

| Section | Clé | Défaut | Rôle |
| --- | --- | --- | --- |
| `[QuickSaves]` | `Enabled` | 1 | Garder une copie de chaque sauvegarde rapide dans l'anneau (0 la désactive et laisse F5 comme dans le jeu d'origine). |
| `[QuickSaves]` | `Count` | 5 | Combien en garder, de 1 à 20. |
| `[ZoneSaves]` | `Enabled` | 1 | Sauvegarder la première fois qu'on entre dans une zone. |
| `[ZoneSaves]` | `Count` | 100 | Combien en garder, de 1 à 100. |
| `[TimedSaves]` | `Interval` | 0 | Sauvegarder toutes les N minutes de jeu dans le monde (le jeu propose 5, 10, 15 et 20 ; toute valeur jusqu'à 240 marche dans le fichier). 0 la désactive. |
| `[TimedSaves]` | `Count` | 5 | Combien en garder, de 1 à 50. |
| `[Debug]` | `LogMessages` | 0 | Journaliser les messages de sauvegarde et de chargement du moteur (pour un rapport de bug). |

Le journal est `Documents\BioWare\Dragon Age\daolib\daoquicksaves.log`.

## Limites connues

- Les libellés des réglages sont en anglais.
- Le bouton « Restore Defaults » de la fenêtre « Plugin Settings » n'atteint pas les réglages des plugins ; utilise le bouton « Reset DAO Quick Saves » de ce plugin.

## Compilation

Visual Studio 2022 avec la charge de travail C++, [vcpkg](https://github.com/microsoft/vcpkg) avec `VCPKG_ROOT` défini, CMake et git. Tout est en 32 bits, comme le jeu.

```
git clone --recursive https://github.com/Wabach/DAOQuicksaves
cd DAOQuickSaves
cmake --preset x86-release
cmake --build --preset x86-release
```

DAOLib arrive comme sous-module git (`extern/DAOLib`) ; voir son [guide](https://whocares66-dev.github.io/DAOLib/guide.html).

## Licence

GPLv3 (voir `LICENSE`), comme DAOLib, que ce plugin intègre à sa compilation. Les bibliothèques sur lesquelles il s'appuie sont listées dans `THIRD-PARTY.txt`.

## Remerciements

- [DAOLib](https://github.com/Whocares66-Dev/DAOLib) de Whocares66-Dev, la bibliothèque qui rend possibles les plugins pour Dragon Age: Origins.
- L'auteur du mod « Plugin Settings », pour la fenêtre de réglages.
- BioWare, pour le jeu.
- Ce plugin a été écrit avec l'aide de Claude, un assistant IA d'Anthropic. <!-- Modifie ou supprime cette ligne comme tu le souhaites ; certains sites demandent une mention. -->
