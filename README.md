# Machine Learning : programmation algorithmique

Quatre notebooks Python dans lesquels des algorithmes d’optimisation et d’estimation sont implémentés « à la main » avec NumPy, puis étudiés sur des données synthétiques.

## Contenu

| Notebook | Sujet | Ce qu’on y trouve |
|---|---|---|
| [`projet_1.ipynb`](projet_1.ipynb) | Descente de gradient avec moment | Comparaison de GD-m, SGD-m et mini-batch SGD-m en régression linéaire |
| [`projet_2.ipynb`](projet_2.ipynb) | Mélange gaussien | Descente de gradient projetée et algorithme EM |
| [`projet_3.ipynb`](projet_3.ipynb) | Régressions pénalisées | Ridge, Lasso, Elastic-Net et Lasso adaptatif par descente de gradient proximale |
| [`projet_4.ipynb`](projet_4.ipynb) | Régression Ridge et optimisation | Solution analytique, GD, moment, FISTA et SGD |

### Projet 1 : descente de gradient avec moment

- Données corrélées (matrice de Toeplitz) avec bruit hétéroscédastique, `N = 1000`, `d = 50`.
- Vérification du gradient avec `scipy.optimize.check_grad`.
- Choix du pas sur un ensemble de validation, puis 10 répétitions et étude de la taille d’apprentissage.

**Principal résultat :** à nombre d’itérations égal, GD-m et mini-batch sont nettement plus précis que SGD-m ; le mini-batch offre le meilleur compromis entre précision et coût.

### Projet 2 : mélange de deux gaussiennes

- Simulation du mélange et tracé des densités.
- Projections sur le simplexe et sur le cône des matrices semi-définies positives, avec tests unitaires.
- Gradient de la log-vraisemblance vérifié par différences finies.
- Algorithme EM, influence du nombre d’observations et de l’initialisation.

**Principal résultat :** l’algorithme EM est plus simple et plus stable que la descente de gradient projetée, et fait croître la vraisemblance à chaque itération.

### Projet 3 : régressions pénalisées

- Données en grande dimension (`d = 500`, 80 coefficients non nuls) avec forte colinéarité.
- Choix du pas, sélection des hyperparamètres sur validation, 10 répétitions.
- Comparaison des quatre modèles selon le score $Q^2$ et la parcimonie, pour des tailles d’apprentissage de 10 à 190.

**Principal résultat :** avec peu d’observations, les méthodes à pénalité ℓ1 (Lasso et Lasso adaptatif) généralisent mieux que Ridge.

### Projet 4 : régression Ridge

- Trois situations : problème bien conditionné, surparamétrisation (`d > n`) et variables colinéaires.
- Chemins de régularisation et comparaison des vitesses de convergence.

**Principal résultat :** Ridge stabilise fortement les coefficients en cas de colinéarité, et FISTA converge alors bien plus vite que la descente de gradient.

## Installation

```bash
pip install numpy scipy "matplotlib>=3.9" jupyter
```

## Utilisation

```bash
git clone <URL-du-dépôt>
cd <dossier-contenant-les-notebooks>
jupyter notebook
```

Ouvrez un notebook, puis exécutez les cellules dans l’ordre (*Run All*). Les graines aléatoires sont fixées pour la reproductibilité.

Le projet 3 est nettement plus long à exécuter que les autres (plusieurs minutes, surtout la dernière expérience).

## Auteur

Zagalo
