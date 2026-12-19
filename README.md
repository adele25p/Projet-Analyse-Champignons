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

## Compiler le rapport

La compilation du rapport ne nécessite pas l’environnement Python. Il faut installer une distribution LaTeX qui fournit `pdflatex` (par exemple [BasicTeX](https://tug.org/mactex/morepackages.html) sur macOS), puis vérifier que la commande est disponible :

```bash
pdflatex --version
```

Depuis la racine du projet, compiler le fichier deux fois afin de mettre à jour la table des matières :

```bash
pdflatex -interaction=nonstopmode -halt-on-error rapport_projet_Dai_Ponge.tex
pdflatex -interaction=nonstopmode -halt-on-error rapport_projet_Dai_Ponge.tex
```

Le PDF `rapport_projet_Dai_Ponge.pdf` est créé dans le dossier du projet. Les images de couverture doivent rester dans `report_images/` :

- `report_images/dataset-cover.jpg`
- `report_images/logo_enseirb.pdf`

## Commandes de base

```bash
# Vérifier Python et pip utilisés dans l’environnement
python --version
python -m pip --version

# Démarrer Jupyter Notebook
jupyter notebook
```

Jupyter Notebook s’ouvre dans le navigateur. Ouvrez `mushroom_analysis.ipynb` depuis le navigateur ou VS Code, en sélectionnant l’interpréteur/kernel de `envname`. Pour arrêter Jupyter, revenez dans le Terminal et faites `Ctrl+C`.

Lorsque vous avez terminé, quittez l’environnement virtuel avec :

```bash
deactivate
```
