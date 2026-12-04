# UrbanMap Gen

**Génération de cartes routières à partir d’images aériennes par apprentissage profond**

Projet académique — EMSI Marrakech, 5e année IA & Data, 2026–2027.

**Auteures :** Imane Achir et Salma Ben Khallouq. **Encadrante :** Mme Oumayma Ouedrhiri.

## Objectif
Traduire des images aériennes en cartes stylisées et évaluer la cohérence des réseaux routiers extraits. Comparer Pix2Pix standard (A), Pix2Pix avec contours Sobel (B), Pix2Pix avec contours et continuité souple de type clDice (C), et une baseline classique CLAHE/seuillage/morphologie.

![Pipeline](diagrams/01_pipeline.png)

## Données
[Maps Pix2Pix](https://efrosgans.eecs.berkeley.edu/pix2pix/datasets/maps.tar.gz) : 986 paires d’entraînement, 110 de validation interne et 1 098 de test (validation officielle). Redimensionnement 256 × 256, normalisation RGB dans [-1,1], graine 42. Les images sources ne sont pas redistribuées.

## Architecture
![U-Net](diagrams/02_unet.png)
![PatchGAN](diagrams/03_patchgan.png)

Générateur U-Net (54 415 043 paramètres), discriminateur PatchGAN (2 768 705 paramètres, sortie 30 × 30). Adam, lr 0,0002, betas (0,5 ; 0,999). A : GAN + 100 L1 ; B : A + 10 Edge ; C : B + 2 Continuity.

![Continuité](diagrams/04_continuite.png)
![Pertes](diagrams/05_pertes.png)

## Résultats historiques définitifs — test

| Modèle | IoU | Précision pixel | Rappel pixel | F1 pixel | F1 connexion micro |
|---|---:|---:|---:|---:|---:|
| Classique | 0,0752 | 0,0977 | 0,2596 | 0,1359 | 0,0887 |
| A | **0,2798** | 0,5332 | **0,3761** | **0,4238** | 0,1340 |
| B | 0,2429 | 0,5569 | 0,3063 | 0,3763 | 0,0939 |
| C | 0,2713 | **0,5683** | 0,3480 | 0,4107 | **0,1408** |

Scores pixel macro par image, valeurs indéfinies exclues. Connexions : 200 paires par image exploitable, tolérance 3 pixels. C réduit la longueur de fausses routes de 32,17 % par rapport à A. Sur 1 083 images comparables, C améliore le F1 de connexion dans 398 cas, le détériore dans 508 et le laisse inchangé dans 177.

## Reproduction sur Colab
1. Ouvrir `UrbanMap_Gen_Final_Complete.ipynb` dans Google Colab et activer un GPU.
2. Monter Drive. Le chemin par défaut est `/content/gdrive/MyDrive/UrbanMap_Gen`.
3. Consulter `datasets/README.md` et `models/README.md` pour les fichiers nécessaires.
4. Pour réutiliser les résultats historiques, garder `RUN_TRAINING=False`, `RECOMPUTE=False`, `REBUILD_DATASET=False`, `REVIEW_HSV=False`. Ce mode nécessite les données, poids, annotations et CSV historiques privés.
5. Pour reconstruire les données et entraîner de nouveaux modèles, activer `REBUILD_DATASET=True`, `RUN_TRAINING=True` et suivre la section de revue HSV. Les nouveaux résultats sont isolés dans `reproduction_results`. La reproduction exacte des poids historiques n’est pas garantie.

Le notebook est conçu pour Colab ; `requirements.txt` liste les dépendances Python principales sans verrouiller les versions. La configuration JSON est documentaire, non chargée automatiquement par le notebook.

## Limites
Les masques HSV sont des pseudo-annotations. La revue de 30 tuiles (300 points) assistée par IA a identifié 249 vrais positifs et 51 incertains, sans faux positif identifié ; ce n’est pas une validation humaine indépendante ni une mesure du rappel. La sélection des seuils sur validation reste à documenter. Le Break Proxy est un indicateur indirect. Les entraînements successifs ne constituent pas une ablation contrôlée. Le rappel micro de connexion de C (0,0780) est insuffisant pour la navigation directe.

## Références
- [Isola et al., Pix2Pix, CVPR 2017](https://arxiv.org/abs/1611.07004)
- [Ronneberger et al., U-Net, 2015](https://arxiv.org/abs/1505.04597)
- [Shit et al., clDice, CVPR 2021](https://arxiv.org/abs/2003.07311)
- [Dépôt Pix2Pix](https://github.com/junyanz/pytorch-CycleGAN-and-pix2pix)
