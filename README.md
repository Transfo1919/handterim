# Handterim

Pince motorisée avec caméra embarquée, pour le poignet du robot **Unitree G1**. Elle est conçue sous Inventor et en grande partie imprimée en 3D.

![Vue 3D de la pince](docs/pince.png)

Le plan complet est dans **[Mors.pdf](Mors.pdf)** (5 feuilles).

## Fonctionnement

Un seul servomoteur ferme les deux mors en même temps :

1. Le **servo MG996R** fait tourner la barre d'entraînement.
2. Chaque extrémité de la barre tire ou pousse une **bielle**.
3. Chaque bielle déplace un **palier**, qui coulisse sur le rail.
4. Les deux **mors en TPU**, fixés aux paliers, se rapprochent ou s'écartent.

Les mors sont souples et nervurés : ils se déforment autour de l'objet saisi. La caméra, inclinée de 30°, filme la zone de prise.

## Liste des pièces

![Vue éclatée et nomenclature](docs/vue_eclatee.png)

| N° | Qté | Pièce | Fichier |
|:-:|:-:|---|---|
| 1 | 1 | Servomoteur MG996R | `MG996R Motor/MG996R Motor.ipt` |
| 2 | 1 | Adaptateur Unitree G1 / OpenArm | `ImageToStl.com_unitree-g1-openarm-adapter/` |
| 3 | 1 | Caméra USB 1080p Innomaker U20CAM-1080P | `Innomaker-U20CAM-1080P-1 v1/` |
| 4 | 1 | Rail de guidage | `rail.ipt` |
| 5 | 1 | Barre d'entraînement avec palonnier de servo | `barre dentrainemen.iam` |
| 6 | 1 | Support du rail et du servo | `porte_rail - Copie - Copie.ipt` |
| 7 | 2 | Vis à tête cylindrique fendue M2 x 8 (NF E 25-125) | bibliothèque Inventor |
| 8 | 2 | Écrou hexagonal bas M2 (ISO 4036) | bibliothèque Inventor |
| 9 | 1 | Support caméra | `support_cam_piloté.ipt` |
| 10 | 2 | Mors souple en TPU | `Mors_TPU.ipt` |
| 11 | 2 | Palier coulissant | `Palier.ipt` |
| 12 | 2 | Bielle de liaison | `arm.ipt` |

## Cotes principales

| Pièce | Cote | Valeur | Feuille |
|---|---|---|:-:|
| Bielle | Entraxe | 30 mm | 2 |
| Bielle | Diamètre des axes | 5,5 mm | 2 |
| Palier | Alésage pour l'axe de la bielle | 5,7 mm | 3 |
| Palier | Trou de fixation du mors | 2,1 mm | 3 |
| Barre d'entraînement | Entraxe | 70 mm | 4 |
| Barre d'entraînement | Longueur totale | 86 mm | 4 |
| Support caméra | Hauteur x largeur | 90 x 47 mm | 5 |
| Support caméra | Inclinaison | 30° | 5 |
| Support caméra | Trous de fixation | 2 x Ø 3,5 mm, entraxe 27 mm | 5 |

## Impression 3D

Le dossier [`stl/`](stl) contient les pièces prêtes à imprimer :

| Fichier | Contenu |
|---|---|
| `rail.stl` | Rail de guidage |
| `barre_entrainement.stl` | Barre d'entraînement |
| `bati_et_adaptateur.stl` | Support du rail et adaptateur G1 en une seule pièce |

Les autres pièces (mors, paliers, bielles, support caméra) sont à exporter en STL depuis Inventor. Les mors s'impriment en **TPU**.

## Ouvrir le projet

Ouvrir **`Mors.iam`** dans Inventor (2027 ou plus récent). Les fichiers sont liés par leur nom : ne pas les renommer ni les déplacer en dehors d'Inventor.

| Fichier | Contenu |
|---|---|
| `Mors.iam` | Assemblage complet |
| `Mors.ipn` | Vue éclatée |
| `Mors.dwg` | Mise en plan modifiable |
| `Mors.pdf` | Mise en plan à consulter |
