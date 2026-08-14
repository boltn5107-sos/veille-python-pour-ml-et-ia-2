# Veille Python pour ML et IA – Livrable

Groupe : **p1ia_groupe-num**

## Contenu du dossier

| Fichier | Description |
|---|---|
| `notebook_python_pour_ml_et_ia_2.ipynb` | Notebook avec pour chaque concept : **Objectif**, **Syntaxe**, **Exemple** |
| `cheatSheets/Seaborn_Cheat_Sheet.pdf` | Cheat sheet Seaborn (DataCamp) |
| `cheatSheets/Scikit_Learn_Cheat_Sheet.pdf` | Cheat sheet Scikit-learn (DataCamp) |
| `cheatSheets/Keras_Cheat_Sheet.pdf` | Cheat sheet Keras / TensorFlow (DataCamp) |
| `cheatSheets/Scikit_learn_algorithm_cheat_sheet.pdf` | Choix d'algorithme Scikit-learn (officiel) |

## Modules couverts

- **Module 1 – Seaborn** : introduction, histplot, kdeplot, boxplot, violinplot,
  countplot, scatterplot, regplot/lmplot, heatmap, pairplot, personnalisation.
- **Module 2 – Scikit-learn** : présentation, chargement de datasets (load_/fetch_/make_),
  X/y et découpage, prétraitement (scaling, imputation, encodage), fit/predict,
  évaluation, sauvegarde (joblib/pickle) et chargement de modèles.
- **Module 3 – TensorFlow** : tenseurs (constant, Variable, shape/rank/dtype),
  création (zeros/ones/fill/random), opérations, reshape, conversion NumPy,
  tf.data, Keras (Sequential/Dense), workflow (compile/fit/evaluate/predict),
  sauvegarde/chargement, inférence, modèles pré-entraînés (applications, Hub).

## Exécution

```bash
pip install seaborn scikit-learn tensorflow matplotlib pandas
jupyter notebook notebook_python_pour_ml_et_ia_2.ipynb
```

> Note : les fonctions `fetch_*` de scikit-learn et les poids d'`applications`
> nécessitent une connexion Internet.

## Sources des cheatSheets

- Seaborn : https://images.datacamp.com/image/upload/v1676302629/Marketing/Blog/Seaborn_Cheat_Sheet.pdf
- Scikit-learn : https://images.datacamp.com/image/upload/v1676302389/Marketing/Blog/Scikit-Learn_Cheat_Sheet.pdf
- Keras : https://images.datacamp.com/image/upload/v1660903348/Keras_Cheat_Sheet_gssmi8.pdf
- Choix d'algorithme : https://scikit-learn.org/stable/machine_learning_map.html
