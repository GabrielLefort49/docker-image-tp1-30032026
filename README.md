## 2.4 - La Mesurer le poids

1 - La taille du dossier tp-docker-image est de 1,12 GB

2 - Pour moi ce qui gonfle le dossier c'est le dossier Node-module avec toute les dependances 


## 3.1 - Ajouter un .dockerignore

1 - Le point positif de mettre le node_module dans le .dockerignore est de reduire considérablement la taille du dossier tp-docker-image.

## 3.5 - Comparer le poids

1 - L'écart de poids entre classic et multistage ?est d'environ 944 MB

2 - Dans le cas présent ce qui fait la différence c'est le .dockerigonre, les Node_module et les fichiers Docker

3 - Oui, en général ça réduit aussi la surface d’attaque. L’image finale contient moins de fichiers, moins d’outils et moins de dépendances. une image plus légère contient souvent moins de binaires, moins de scripts et moins de points d’entrée possibles pour un attaquant

## 4.1 - Inspecter l’historique des layers

1 - dans classic, les plus gros layers viennent de l’image node:20 complète, puis de npm ci et du COPY . .
dans multistage, les plus gros layers viennent encore surtout de l’image de base, mais elle est bien plus légère car vous partez de node:20-slim

2 - Copier package*.json avant le reste permet à Docker de réutiliser le layer npm ci tant que les dépendances n’ont pas changé.

## Bilan

Le build classic produit une image d’environ 1,12 GB, contre environ 202 MB pour le build multistage, soit une réduction d’environ 900 MB. Cette différence s’explique d’abord par l’utilisation de node:20-slim dans le stage runtime, qui est bien plus léger que l’image node:20 complète. Ensuite, le multi-stage ne copie dans l’image finale que les éléments nécessaires à l’exécution : server.js, public et les dépendances de production. Les dépendances de développement comme eslint, ainsi que les fichiers inutiles au runtime, ne sont donc pas embarqués. Cela réduit aussi la surface d’attaque, car l’image finale contient moins de composants potentiellement vulnérables. Enfin, une amélioration possible pour la production serait d’exécuter l’application avec un utilisateur non root afin de renforcer la sécurité du conteneur.