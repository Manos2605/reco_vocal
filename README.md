# Projet de reconnaissance vocale

Ce projet utilise des enregistrements audio WAV pour entraîner un modèle de reconnaissance de sons à l'aide de spectrogrammes Mel et d'un réseau de neurones convolutionnel (CNN).

## Structure du projet

- `audio_raw/` : contient les fichiers audio d'entraînement au format WAV.
  - `audio_raw/chat/`
  - `audio_raw/chien/`
- `audio_spectrograms/` : dossier de sortie pour les images de spectrogrammes générées.
- `main.ipynb` : notebook principal qui génère les spectrogrammes, charge les données, entraîne le modèle et effectue des prédictions.

## Étapes principales

1. Génération des spectrogrammes Mel à partir des fichiers audio.
2. Chargement des images générées dans un dataset TensorFlow.
3. Définition et entraînement d'un CNN pour classer les sons.
4. Évaluation du modèle sur un jeu de validation.
5. Prédiction d'un audio inconnu avec le modèle entraîné.

## Prérequis

- Python 3.x
- `tensorflow`
- `librosa`
- `matplotlib`
- `numpy`

Installez les dépendances avec :

```bash
pip install tensorflow librosa matplotlib numpy
```

## Utilisation

1. Placez vos fichiers WAV dans `audio_raw/chat/` et `audio_raw/chien/`.
2. Ouvrez `main.ipynb` et exécutez les cellules du notebook.
3. Le notebook générera les spectrogrammes, entraînera le modèle et affichera les résultats.

## Remarques

- Le modèle utilise un `batch_size` de 1 et un `validation_split` de 20 %.
- Ajustez les paramètres `EPOCHS`, `BATCH_SIZE` et `IMAGE_SIZE` dans `main.ipynb` si nécessaire.
