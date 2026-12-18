# OnyxROM 7.0.2
### Samsung Galaxy A7 (2018)

Ce dépôt rassemble des ressources pour le **Samsung Galaxy A7 (2018)**, nom de code **a7y18lte**. La cible demandée est **OnyxROM 7.0.2**, basée sur **One UI 7 / Android 15**.

> [!IMPORTANT]
> **OnyxROM n’est pas actuellement incluse dans ce dépôt.** Les images présentes sont des fichiers historiques TrebleDroid et un kernel distinct ; elles ne constituent pas le paquet OnyxROM. Ne les flashez pas avec OnyxROM, sauf si l’auteur de la ROM confirme explicitement leur compatibilité.

## ROM de référence

- **OnyxROM 7.0.2 — fil de publication et instructions officielles :** [XDA Developers](https://xdaforums.com/t/rom-15-one-ui-7-0-a750f-fn-g-gn-onyxrom-7-0-2-for-galaxy-a7-2018.4810748/)
- Le titre du fil mentionne les variantes **SM-A750F, SM-A750FN, SM-A750G et SM-A750GN**. Vérifiez la liste de compatibilité et les prérequis détaillés dans le fil avant toute installation.
- Téléchargez la ROM et suivez exclusivement les instructions de son mainteneur. Ce README ne remplace pas le guide officiel.

## Fichiers actuellement présents

| Chemin | Contenu actuel | Source / statut |
|---|---|---|
| `rom/system-td-arm64-ab-vndklite-vanilla.img.xz` | GSI TrebleDroid arm64 A/B vndklite vanilla, Android 15 | [Release TrebleDroid `ci-20250117`](https://github.com/TrebleDroid/treble_experimentations/releases/tag/ci-20250117). **Ce n’est pas OnyxROM.** |
| `kernel/boot.img` | Image de démarrage/kernel personnalisé (environ 32 MiB) | [Release Hari-Pi `8570639315`](https://github.com/Hari-Pi/kernel_samsung_a7y18lte/releases/tag/8570639315). Compatibilité avec OnyxROM non établie ici. |

Ces deux fichiers sont conservés à titre de ressources historiques et restent distincts d’OnyxROM. Le dépôt ne fournit pas encore d’archive OnyxROM vérifiée.

## Cloner le dépôt

Les images volumineuses sont suivies avec **Git LFS**. Installez Git LFS avant le clonage pour récupérer les fichiers complets :

```bash
git lfs install
git clone https://github.com/teremuhamblin/VanillaIMG.git
```

Après un clonage sans Git LFS, les fichiers volumineux peuvent apparaître sous forme de pointeurs texte ; consultez la [documentation Git LFS](https://git-lfs.com/) pour les récupérer.

## Précautions

- Vérifiez précisément le modèle de l’appareil et les prérequis de la version choisie avant de flasher.
- Effectuez une sauvegarde complète : le flashage et le formatage peuvent effacer les données, provoquer un appareil inutilisable ou annuler la garantie.
- Ne mélangez pas les instructions GSI TrebleDroid avec celles d’OnyxROM. N’utilisez pas les fichiers de ce dépôt pour compléter l’installation d’OnyxROM sans confirmation explicite de son mainteneur.
- Pour les recovery, le firmware et les autres ressources propres à l’appareil, consultez le [dépôt de ressources a7y18lte de Hari-Pi](https://github.com/Hari-Pi/a7y18lte-Resources).

## Licence

Ce projet est distribué sous la **[Apache License 2.0](LICENSE)**.

## Responsabilité

Consultez les conditions propres aux projets liés. Toute installation est effectuée à vos risques ; l’auteur de ce dépôt ne garantit ni la compatibilité ni l’absence de perte de données ou de dommages.
