# Estimation du prix des appartements à Paris (DVF 2021-2025)

Projet de Data Mining & Machine Learning (MSc INSEEC) : prédire le prix de vente d'un appartement parisien à partir de ses caractéristiques et de sa localisation.

## Contenu
- `ML_Estimation_Immobiliere_Paris.ipynb` : notebook exécuté (prêt pour Google Colab)
  1. Collecte et fusion des données, prétraitement, objectifs du Data Mining, outliers (boxplots, histogrammes), analyse des variables, matrice de corrélation
  2. Feature processing, découpage Train / Validation / Test (70/15/15), régression linéaire, évaluation
  3. Deuxième itération : log(prix), log(surface), prix au m² de référence, distance au centre, Ridge, Gradient Boosting
- `data/insee_ipla_paris_appart_010567012.csv` : indice Notaires-Insee utilisé pour actualiser les prix
- `requirements.txt`

Les fichiers DVF ne sont pas versionnés : le notebook les télécharge automatiquement depuis data.gouv.fr.

## Résultats (jeu de test, 20 463 ventes)
| Modèle | R² | MAE | MAPE |
|---|---|---|---|
| Baseline (prix moyen) | 0,00 | 305 440 € | 85,5 % |
| Itération 1 : régression linéaire | 0,88 | 96 292 € | 21,6 % |
| Itération 2 : Ridge, log(prix) + features enrichies | 0,91 | 79 404 € | 15,5 % |
| Itération 2 : Gradient Boosting | 0,92 | 73 488 € | 14,4 % |

## Sources
- **DVF géolocalisées** (DGFiP / Etalab), Paris, 2021 à 2025 : https://www.data.gouv.fr/datasets/demandes-de-valeurs-foncieres-geolocalisees
- **Notice descriptive DVF** (DGFiP) : https://www.data.gouv.fr/fr/datasets/demandes-de-valeurs-foncieres/
- **Indice Notaires-Insee des prix des logements anciens, Paris, appartements** (série brute, base 100 en 2015, identifiant 010567012) : https://www.insee.fr/fr/statistiques/serie/010567012

## Lancer le projet
```bash
pip install -r requirements.txt
jupyter notebook ML_Estimation_Immobiliere_Paris.ipynb
```
Ou ouvrir le notebook dans Google Colab.
