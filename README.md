# Reconnaissance des formes

Travaux pratiques du module *Reconnaissance des formes* (Master 1 MLSD) :
traitement d'images et reconnaissance de formes en Python avec OpenCV,
NumPy et Matplotlib.

## Contenu

| Exercice | Sujet | Notebook |
|---|---|---|
| 1 | Échantillonnage et quantification d'une image | [`exercice1/exercice1.ipynb`](exercice1/exercice1.ipynb) |
| 2 | Types d'images : couleur, niveaux de gris, binaire, canaux RGB | [`exercice2/exercice2.ipynb`](exercice2/exercice2.ipynb) |
| 3 | Canal alpha (RGBA) et composition sur fond coloré | [`exercice3/exercice3.ipynb`](exercice3/exercice3.ipynb) |
| 4 | Influence du contraste sur l'image et son histogramme | [`exercice4/exercice4.ipynb`](exercice4/exercice4.ipynb) |
| 5 | Transformations géométriques : translation, rotation, réduction | [`exercice5/exercice5.ipynb`](exercice5/exercice5.ipynb) |

### Échantillonnage et quantification

![Échantillonnage et quantification](exercice1/figures/resultat_exercice1.png)

### Types d'images

![Types d'images](exercice2/figures/resultat_exercice2.png)

### Canal alpha

![Canal alpha](exercice3/figures/resultat_exercice3.png)

### Histogramme et contraste

![Histogramme et contraste](exercice4/figures/resultat_exercice4.png)

### Transformations géométriques

![Transformations géométriques](exercice5/figures/resultat_exercice5.png)

## Structure

```
.
├── images/          Images d'entrée utilisées par les exercices
├── exerciceN/
│   ├── exerciceN.ipynb
│   └── figures/     Figures produites par le notebook
├── pyproject.toml   Dépendances du projet
└── uv.lock          Versions figées des dépendances
```

## Installation

Le projet utilise [uv](https://docs.astral.sh/uv/) et Python ≥ 3.12.

```bash
git clone https://github.com/Artmis137/reconnaissances-formes.git
cd reconnaissances-formes
uv sync
```

## Utilisation

```bash
uv run jupyter lab
```

Ouvrir ensuite le notebook de l'exercice et exécuter les cellules dans
l'ordre. Les chemins sont relatifs au dossier du notebook.

## Dépendances principales

- OpenCV : lecture et redimensionnement des images
- NumPy : calcul matriciel
- Matplotlib : affichage
- JupyterLab : exécution des notebooks (dépendance de développement)

Author : Mamadou NIMAGA. 