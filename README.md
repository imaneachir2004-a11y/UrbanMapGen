# UrbanMap Gen

## Présentation du projet

UrbanMap Gen est un projet académique en Intelligence Artificielle et Data visant à générer automatiquement des cartes routières à partir d'images aériennes grâce aux réseaux antagonistes génératifs conditionnels (cGAN).

Le projet repose sur l'architecture Pix2Pix et étudie l'apport de la détection des contours et de la régularisation de la continuité topologique des réseaux routiers.

## Objectifs

- Transformer des images aériennes en cartes routières.
- Implémenter une architecture Pix2Pix basée sur U-Net et PatchGAN.
- Améliorer la représentation des contours routiers.
- Étudier la continuité et la connectivité des routes générées.
- Comparer les performances de trois variantes du modèle.
- Évaluer les résultats par rapport à une méthode classique de traitement d'images.

## Technologies utilisées

- Python
- PyTorch
- Torchvision
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Scikit-image
- Google Colab — GPU NVIDIA Tesla T4

## Dataset

Le projet utilise le dataset Maps associé à Pix2Pix.

[Dataset original](https://efrosgans.eecs.berkeley.edu/pix2pix/datasets/maps.tar.gz)

### Dataset réalisé

Les images originales sont séparées en images aériennes et cartes cibles, redimensionnées à 256 × 256 pixels. Les masques routiers sont générés automatiquement par seuillage HSV.

| Ensemble | Nombre d'exemples |
|---|---:|
| Entraînement | 986 |
| Validation | 110 |
| Test | 1098 |
| Total | 2194 |

Caractéristiques du dataset prétraité :

- 6582 fichiers PNG.
- Résolution : 256 × 256 pixels.
- Taille totale : 431,44 Mo.
- Couverture routière moyenne : 10,01 %.
- 116 masques vides.
- Métadonnées enregistrées au format CSV.
- Aucun fichier manquant lors de la vérification.

Les images du dataset ne sont pas redistribuées dans ce dépôt. Le notebook contient la procédure de reconstruction du dataset prétraité.

## Architecture et modèles

### Modèle A — Pix2Pix

Architecture de référence combinant un générateur U-Net, un discriminateur PatchGAN et une fonction de perte adversariale associée à une perte L1.

### Modèle B — Pix2Pix + Edge Loss

Extension du modèle A avec une fonction de perte basée sur les contours de Sobel.

### Modèle C — Pix2Pix + Edge Loss + Continuity Loss

Extension intégrant une régularisation différentiable inspirée de clDice afin de favoriser la continuité des structures routières.

## Résultats expérimentaux

### Évaluation sur l'ensemble de test

| Modèle | IoU | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| A — Pix2Pix | 0.2906 | 0.5043 | 0.4095 | 0.4364 |
| B — Edge Loss | 0.2642 | 0.5256 | 0.3485 | 0.4030 |
| C — Edge + Continuity | 0.2912 | 0.5328 | 0.3950 | 0.4347 |

### Évaluation de la connectivité

| Modèle | Precision | Recall | F1-score |
|---|---:|---:|---:|
| A | 0.6957 | 0.0979 | 0.1717 |
| B | 0.7454 | 0.0658 | 0.1209 |
| C | 0.6805 | 0.1176 | 0.2006 |

Le modèle C obtient le meilleur IoU et le meilleur F1-score de connectivité, tandis que le modèle A conserve le meilleur F1-score pixel à pixel.

Le modèle C présente une amélioration relative d'environ 16,8 % du F1-score de connectivité par rapport au modèle A.

## Exécution du projet

1. Télécharger le dataset original.
2. Ouvrir le notebook dans Google Colab.
3. Activer un environnement GPU.
4. Connecter Google Drive.
5. Configurer les chemins des données et des modèles.
6. Exécuter les cellules de préparation et d'évaluation.

[Ouvrir le notebook dans Google Colab](https://colab.research.google.com/github/imaneachir2004-a11y/UrbanMapGen/blob/main/UrbanMap_Gen_Final.ipynb)

Les poids sauvegardés sont nécessaires pour reproduire directement les évaluations sans réentraînement.

## Limites et perspectives

- Les masques HSV constituent des annotations automatiques imparfaites.
- Certaines routes fines ou discontinues restent difficiles à détecter.
- Le rappel de connectivité demeure faible.
- Les initialisations successives et les durées d'entraînement différentes limitent l'attribution des améliorations à une seule fonction de perte.
- Une validation humaine indépendante et des expérimentations supplémentaires permettraient de renforcer les conclusions.

## Cadre académique

Projet UrbanMap Gen — Cycle ingénieur, Intelligence Artificielle et Data.

EMSI Marrakech — Année universitaire 2026-2027.S
