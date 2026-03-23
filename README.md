# Mini-Projet Deep Learning : Perceptron Multicouche (MLP)

Ce dépôt contient le code source et le rapport scientifique du mini-projet d'étude des réseaux de neurones profonds (Perceptron Multicouche - MLP). 
L'objectif est de classifier des images de vêtements (jeu de données **Fashion-MNIST**), tout en analysant expérimentalement l'impact des hyperparamètres et le phénomène de surapprentissage (overfitting).

---

## Structure du projet

* `mlp_project.ipynb` : Le notebook Jupyter contenant l'intégralité du code source (implémentations "From Scratch" et API PyTorch, entraînement, et génération des résultats).

---

## Prérequis et Installation

Pour garantir la reproductibilité absolue des résultats, un environnement Python 3.8 (ou supérieur) est requis. 

Ouvrez votre terminal et exécutez la commande suivante pour installer les bibliothèques nécessaires :

```bash
pip install torch torchvision numpy matplotlib
pip install d2l==1.0.3
```

---

## Comment reproduire les résultats

Pour obtenir exactement les mêmes graphiques et résultats expérimentaux que ceux présentés dans le rapport scientifique, veuillez suivre ces étapes dans l'ordre :

### Étape 1 : Démarrer l'environnement
Placez-vous à la racine du dossier contenant le projet et lancez Jupyter Notebook depuis votre terminal :
```bash
jupyter notebook mlp_project.ipynb
```

### Étape 2 : Chargement et Initialisation
1. Exécutez la **première cellule** pour importer les bibliothèques (`torch`, `d2l`, `matplotlib`, etc.) et télécharger le jeu de données **Fashion-MNIST**.
2. Exécutez séquentiellement les cellules suivantes pour compiler les architectures du modèle MLP (version manuelle et version concise) et définir la fonction d'entraînement avec Early Stopping.

### Étape 3 : Lancement des expérimentations (Génération des graphiques)
Allez à la fin du notebook pour lancer les campagnes d'expériences :

1. **Expérience sur la capacité du modèle (Nombre de neurones $h$) :**
   * **Action :** Exécutez la cellule contenant la boucle `hidden_list = [32, 128, 256, 512]`.
   * *Note : L'entraînement utilise un mécanisme d'Early Stopping (patience = 3). L'exécution prendra quelques minutes.*
   * **Résultat attendu :** Les courbes "Test/Validation Accuracy" et le "Gap de surapprentissage" s'afficheront à l'écran. 

2. **Expérience sur la dynamique d'apprentissage (Learning Rate $lr$) :**
   * **Action :** Exécutez la dernière cellule contenant la boucle `lr_list = [0.01, 0.1, 0.5]`.
   * **Résultat attendu :** Les courbes illustrant l'impact du taux d'apprentissage sur la stabilité et la vitesse de convergence s'afficheront.
