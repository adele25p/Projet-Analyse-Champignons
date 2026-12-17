# Analyse de données — Champignons

Ce projet explore les liens entre les caractéristiques des champignons et leur comestibilité, à partir du dataset **Mushroom Classification**. L’analyse étudie les associations entre les différentes variables et la classe (`class`), qui distingue les champignons comestibles des champignons vénéneux. Elle est présentée dans le notebook `mushroom_analysis.ipynb`.

## Dataset

- Source : [Mushroom Classification — Kaggle](https://www.kaggle.com/datasets/uciml/mushroom-classification)
- Fichier utilisé : [`mushrooms.csv`](./mushrooms.csv), à la racine du projet.
- Les colonnes décrivent notamment le chapeau, les lamelles, le pied, les spores et l’habitat. Les valeurs sont principalement catégorielles.

## Mise en place sur macOS

Les commandes suivantes s’exécutent dans Terminal, depuis le dossier du projet. Python 3.10 ou une version ultérieure est recommandé.

```bash
# Cloner le projet
git clone https://github.com/adele25p/Projet-Analyse-Champignons.git
cd Projet-Analyse-Champignons

# Créer puis activer l’environnement virtuel
python3 -m venv envname
source envname/bin/activate

# Installer les dépendances d’analyse et Jupyter
pip3 install numpy matplotlib jupyter pandas prince
```

Si le projet est déjà présent sur votre ordinateur, commencez directement par `cd` vers son dossier. À chaque nouvelle session de travail, réactivez l’environnement avec :

```bash
source envname/bin/activate
```

## Commandes de base

```bash
# Vérifier Python et pip utilisés dans l’environnement
```bash
python --version
python -m pip --version
```

# Démarrer Jupyter Notebook
```bash
jupyter notebook
```

# Quitter l’environnement virtuel lorsque vous avez terminé
```bash
deactivate
```

Jupyter Notebook s’ouvre dans le navigateur. Ouvrez `mushroom_analysis.ipynb` depuis le navigateur ou VS Code, en sélectionnant l’interpréteur/kernel de `envname`. Pour arrêter Jupyter, revenez dans le Terminal et faites `Ctrl+C`.