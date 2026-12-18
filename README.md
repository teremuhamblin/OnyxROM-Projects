<div align="center">

# 🚀 **ONYXROM // PROJECT OS**
### `Samsung Galaxy A7 (2018)` · `a7y18lte`

---

![Platform](https://img.shields.io/badge/PLATFORM-ANDROID_15-0A84FF?style=for-the-badge&logo=android&logoColor=white)
![Interface](https://img.shields.io/badge/INTERFACE-ONE_UI_7-8A2BE2?style=for-the-badge&logo=samsung&logoColor=white)
![Target](https://img.shields.io/badge/TARGET-ONYXROM_7.0.2-FF2D55?style=for-the-badge)
![License](https://img.shields.io/badge/LICENSE-APACHE_2.0-30D158?style=for-the-badge)

---

[![Release](https://img.shields.io/badge/📦_ROM_RELEASE-XDA_FORUM-FF9F0A?style=for-the-badge)](https://xdaforums.com/t/rom-15-one-ui-7-0-a750f-fn-g-gn-onyxrom-7-0-2-for-galaxy-a7-2018.4810748/)
[![Kernel](https://img.shields.io/badge/⚙️_HISTORIQUE-KERNEL-5E5CE6?style=for-the-badge)](https://github.com/Hari-Pi/kernel_samsung_a7y18lte)
[![Resources](https://img.shields.io/badge/🧰_Ressources-a7y18lte-64D2FF?style=for-the-badge)](https://github.com/Hari-Pi/a7y18lte-Resources)

<br>

**<sub>Custom Android Ecosystem · Device-Specific Resources · Verified Sources</sub>**

</div>

---

> [!CAUTION]
> ## 🔴 STATUT CRITIQUE — COMPATIBILITÉ NON VALIDÉE
>
> **OnyxROM 7.0.2 n’est actuellement pas distribuée depuis ce dépôt.**
>
> Les anciens fichiers conservés dans les dossiers `rom/` et `kernel/` sont des ressources historiques distinctes d’OnyxROM. Ils ne doivent pas être assimilés à une archive officielle, ne sont pas garantis compatibles avec OnyxROM et ne doivent être flashés qu’après confirmation explicite de son mainteneur.

## 🧭 Mission du projet

Ce dépôt centralise les ressources utiles au **Samsung Galaxy A7 (2018)**, nom de code **`a7y18lte`**, dans le cadre du projet **OnyxROM 7.0.2** — basé sur **One UI 7 / Android 15**.

L’objectif opérationnel est simple : séparer clairement les actifs vérifiés, les archives historiques et les ressources tierces afin d’éviter toute erreur de compatibilité lors du flashage.

<div align="center">

```mermaid
%%{init: {'theme':'base','themeVariables': {'primaryColor':'#0A84FF','primaryTextColor':'#FFFFFF','primaryBorderColor':'#64D2FF','lineColor':'#8E8E93','secondaryColor':'#5E5CE6','tertiaryColor':'#1C1C1E','fontFamily':'Inter, Segoe UI, sans-serif'}}}%%
flowchart LR
    A([📱 Appareil
Samsung A7 2018]) --> B{🔎 Identification
Modèle exact}
    B -->|SM-A750F| C[⚙️ Vérification
Firmware & Recovery]
    B -->|SM-A750FN| C
    B -->|SM-A750G| C
    B -->|SM-A750GN| C
    C --> D{🛡️ Source
validée ?}
    D -->|Non| X[⛔ STOP
Ne pas flasher]
    D -->|Oui| E[💾 Sauvegarde
complète]
    E --> F{📦 Package
Officiel OnyxROM ?}
    F -->|Oui| G[🟢 Installation
selon le guide officiel]
    F -->|Historique / GSI| H[🟠 Usage technique
hors OnyxROM]
    G --> I([✅ Device prêt])
    H --> J([⚠️ Compatibilité à confirmer])

    classDef device fill:#0A84FF,stroke:#64D2FF,stroke-width:3px,color:#fff
    classDef verify fill:#5E5CE6,stroke:#BF5AF2,stroke-width:2px,color:#fff
    classDef safe fill:#30D158,stroke:#9BF2A5,stroke-width:3px,color:#000
    classDef caution fill:#FF9F0A,stroke:#FFD60A,stroke-width:2px,color:#000
    classDef stop fill:#FF453A,stroke:#FF6961,stroke-width:3px,color:#fff

    class A,G,I device
    class B,C,D verify
    class E,F safe
    class H,J caution
    class X stop
```

</div>

## 📡 Architecture du dépôt

| Zone | Rôle | Statut opérationnel |
|:---:|:---|:---:|
| [`rom/`](rom/README.md) | Documentation et futures images système | ![Status](https://img.shields.io/badge/EMPTY-HISTORIQUE_ONLY-FF9F0A?style=flat-square) |
| [`kernel/`](kernel/README.md) | Documentation et futures images de démarrage/kernel | ![Status](https://img.shields.io/badge/EMPTY-HISTORIQUE_ONLY-FF9F0A?style=flat-square) |
| [`LICENSE`](LICENSE) | Licence Apache 2.0 | ![Status](https://img.shields.io/badge/VERIFIED-APACHE_2.0-30D158?style=flat-square) |

## 📱 Matrice de compatibilité

| Modèle | Variante | Code | Statut documentaire |
|:---|:---|:---:|:---:|
| Galaxy A7 (2018) | SM-A750F | `a7y18lte` | À vérifier |
| Galaxy A7 (2018) | SM-A750FN | `a7y18lte` | À vérifier |
| Galaxy A7 (2018) | SM-A750G | `a7y18lte` | À vérifier |
| Galaxy A7 (2018) | SM-A750GN | `a7y18lte` | À vérifier |

> **⚠️ Le nom du dépôt ou du modèle ne vaut pas preuve de compatibilité.** Consultez systématiquement les prérequis officiels du mainteneur avant toute manipulation.

## 🗂️ Ressources historiques

Aucun paquet ROM ou image kernel n’est actuellement disponible dans ce dépôt.

| Ressource | Nature | Source | Conclusion |
|:---|:---|:---|:---|
| **Image GSI TrebleDroid** | `system` arm64 A/B · `vndklite` · vanilla · Android 15 | [Release `ci-20250117`](https://github.com/TrebleDroid/treble_experimentations/releases/tag/ci-20250117) | ❌ Ce n’est pas OnyxROM |
| **Boot/kernel personnalisé** | Image de démarrage historique | [Release Hari-Pi `8570639315`](https://github.com/Hari-Pi/kernel_samsung_a7y18lte/releases/tag/8570639315) | ❌ Compatibilité OnyxROM non établie |

Ces éléments sont conservés uniquement comme traces techniques historiques. Ils ne constituent ni une ROM complète ni une suite d’installation validée.

## 🔄 Cycle opérationnel recommandé

```mermaid
%%{init: {'theme':'dark','themeVariables': {'actorBkg':'#0A84FF','actorBorder':'#64D2FF','actorTextColor':'#FFFFFF','signalColor':'#BF5AF2','labelBoxBkgColor':'#1C1C1E','labelTextColor':'#FFFFFF','loopTextColor':'#FFD60A','noteBkgColor':'#2C2C2E','noteTextColor':'#FFFFFF','sequenceNumberColor':'#000000','fontFamily':'JetBrains Mono, Consolas, monospace'}}}%%
sequenceDiagram
    autonumber
    actor U as 👤 Utilisateur
    participant D as 📱 Galaxy A7
    participant R as 📦 Source ROM
    participant V as 🛡️ Mainteneur
    participant B as 💾 Sauvegarde

    U->>D: Identifie le modèle exact
    D-->>U: Variante & boot configuration
    U->>R: Ouvre le fil officiel
    R->>V: Expose les prérequis
    V-->>U: Compatibilité / outils / procédure
    U->>B: Sauvegarde totale
    B-->>U: Restauration disponible

    alt Source validée
        U->>D: Installation selon le guide officiel
        D-->>U: Premier démarrage
    else Source incertaine
        U--xD: Installation bloquée
        Note over U,D: Aucun flashage sans validation
    end
```

## 📦 Installation et distribution

Le paquet officiel doit être obtenu depuis le fil publié par le mainteneur :

- **[OnyxROM 7.0.2 — XDA Developers](https://xdaforums.com/t/rom-15-one-ui-7-0-a750f-fn-g-gn-onyxrom-7-0-2-for-galaxy-a7-2018.4810748/)**
- Suivez exclusivement la procédure indiquée dans le fil officiel.
- Ne combinez pas TrebleDroid, images historiques et instructions OnyxROM.
- Confirmez le modèle, le firmware, le recovery, le format requis et les prérequis réseau.

### Cloner ce dépôt

```bash
git lfs install
git clone https://github.com/teremuhamblin/OnyxROM-Projects.git
cd OnyxROM-Projects
```

> [!NOTE]
> Les archives binaires volumineuses doivent être suivies avec **Git LFS**. Après un clonage sans Git LFS, les fichiers peuvent apparaître comme des pointeurs texte. Consultez la [documentation Git LFS](https://git-lfs.com/).

## 🧩 Stack & informations système

```mermaid
%%{init: {'theme':'base','themeVariables': {'primaryColor':'#1C1C1E','primaryTextColor':'#FFFFFF','primaryBorderColor':'#0A84FF','lineColor':'#64D2FF','tertiaryColor':'#2C2C2E','fontFamily':'JetBrains Mono, monospace'}}}%%
mindmap
  root((ONYXROM
PROJECT OS))
    Device
      Samsung Galaxy A7
      2018
      a7y18lte
      SM-A750F
      SM-A750FN
      SM-A750G
      SM-A750GN
    Platform
      Android 15
      One UI 7
      A/B Treble
    Assets
      ROM documentation
      Kernel documentation
      Historical GSI
      Historical boot image
    Governance
      Official maintainer
      Source verification
      Apache 2.0
      Risk disclosure
```

## 🛡️ Checkpoint avant flash

```text
[ ] Sauvegarde complète des données créée
[ ] Modèle exact identifié sur l’appareil
[ ] Variante confirmée comme compatible
[ ] Firmware et recovery compatibles vérifiés
[ ] Source officielle du mainteneur confirmée
[ ] Charge batterie suffisante
[ ] Préparation de récupération connue
[ ] Procédure de restauration disponible
```

## ⚠️ Précautions de sécurité

- Effectuez une sauvegarde complète avant chaque modification système.
- Un flashage incorrect peut effacer les données, empêcher le démarrage ou annuler la garantie.
- Ne flashez aucun fichier sans vérification indépendante de sa signature, de sa source et de sa compatibilité.
- Ne mélangez pas les instructions GSI TrebleDroid avec celles d’OnyxROM.
- Pour les recovery, firmware et ressources propres à l’appareil : [a7y18lte-Resources](https://github.com/Hari-Pi/a7y18lte-Resources).

## ⚖️ Licence

Ce projet est distribué sous la **[Apache License 2.0](LICENSE)**.

Les projets tiers restent soumis à leurs propres licences et conditions. Toute utilisation d’une image ou d’une ROM tierce relève exclusivement de la responsabilité de l’utilisateur.

## 🧾 Responsabilité

Aucune compatibilité, disponibilité ou absence de perte de données n’est garantie. Toute installation est effectuée à vos risques. L’auteur de ce dépôt ne peut être tenu responsable des dommages matériels, logiciels ou de la perte de données.

---

<div align="center">

**🟣 ONYXROM PROJECT OS**

`A7 2018` · `a7y18lte` · `One UI 7` · `Android 15`

[![Back to top](https://img.shields.io/badge/▲_BACK_TO_TOP-0A84FF?style=for-the-badge)](#onyxrom--project-os)

</div>
