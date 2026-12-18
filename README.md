# Estimation du prix des appartements à Paris (DVF 2021-2025)

Projet de Data Mining & Machine Learning (MSc INSEEC) : prédire le prix de vente d'un appartement parisien à partir de ses caractéristiques et de sa localisation.

## Contenu
- `ML_Estimation_Immobiliere_Paris.ipynb` : notebook exécuté (prêt pour Google Colab)
  1. Collecte et fusion des données, prétraitement, objectifs du Data Mining, outliers (boxplots, histogrammes), analyse des variables, matrice de corrélation
  2. Feature processing, découpage Train / Validation / Test (70/15/15), régression linéaire, évaluation
  3. Deuxième itération : log(prix), log(surface), prix au m² de référence, distance au centre, Ridge, Gradient Boosting, validation chronologique (train 2021-2024, test 2025), conclusion générale
- `data/insee_ipla_paris_appart_010567012.csv` : indice Notaires-Insee utilisé pour actualiser les prix
- `data/dvf_paris_appartements_clean.csv.gz` : jeu nettoyé exporté par le notebook (136 424 ventes d'appartements, prix actualisés)
- `requirements.txt`

Les fichiers DVF bruts ne sont pas versionnés : le notebook les télécharge automatiquement depuis data.gouv.fr.

## Résultats
| Modèle | Test aléatoire (20 463 ventes) | | Test 2025 chronologique (26 895 ventes) | |
|---|---|---|---|---|
| | R² | MAE | R² | MAE |
| Baseline (prix moyen) | 0,00 | 307 161 € | | |
| Itération 1 : régression linéaire | 0,88 | 95 770 € | 0,87 | 98 806 € |
| Itération 2 : Ridge, log(prix) + features enrichies | 0,91 | 79 057 € | 0,90 | 82 309 € |
| Itération 2 : Gradient Boosting | 0,92 | 73 142 € | 0,92 | 75 519 € |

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
