# Datasets UrbanMap Gen

## Dataset original

Maps Pix2Pix :
https://efrosgans.eecs.berkeley.edu/pix2pix/datasets/maps.tar.gz

## Dataset realise

Le dataset pretraite contient :

- 986 exemples d'entrainement
- 110 exemples de validation
- 1098 exemples de test
- 2194 exemples au total
- 6582 fichiers PNG
- Resolution : 256 x 256 pixels
- Taille : 431,44 Mo
- 116 masques vides
- Couverture routiere moyenne : 10,01 %
- Aucun fichier manquant

Chaque exemple contient une image aerienne,
une carte cible et un masque routier HSV.

Le fichier metadata.csv decrit les exemples.

Les masques sont des annotations automatiques,
et non une verite terrain validee manuellement.

Les images ne sont pas redistribuees sur GitHub.
La reconstruction est documentee dans le notebook.
