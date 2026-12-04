# D'un simple neurone à un robot qui chante

Notebooks Google Colab du livre *D'un simple neurone à un robot qui chante - Comprendre les bases de l'intelligence artificielle de l'intérieur*, de Marc Lemaire.

Chaque notebook s'ouvre directement dans Google Colab : aucune installation n'est nécessaire, il suffit d'un compte Google. Vous travaillez sur votre propre copie, l'original reste intact.

## Les notebooks

| Projet | Fichier | Lien |
| --- | --- | --- |
| Inférence sur un modèle pré-entraîné | `CH05_01_exemple_numerique_inference.ipynb` | [Ouvrir dans Colab](https://colab.research.google.com/github/pedagogie-ia-marc-lemaire/neurone-robot-qui-chante/blob/main/CH05_01_exemple_numerique_inference.ipynb) |
| Apprentissage d'un classificateur | `CH05_02_apprentissage_classification.ipynb` | [Ouvrir dans Colab](https://colab.research.google.com/github/pedagogie-ia-marc-lemaire/neurone-robot-qui-chante/blob/main/CH05_02_apprentissage_classification.ipynb) |
| Reconnaissance de chiffres manuscrits (MNIST) | `CH05_03_reconnaissance_chiffres_MNIST.ipynb` | [Ouvrir dans Colab](https://colab.research.google.com/github/pedagogie-ia-marc-lemaire/neurone-robot-qui-chante/blob/main/CH05_03_reconnaissance_chiffres_MNIST.ipynb) |
| Autoencodeur sur MNIST | `CH06_01_autoencodeur_MNIST.ipynb` | [Ouvrir dans Colab](https://colab.research.google.com/github/pedagogie-ia-marc-lemaire/neurone-robot-qui-chante/blob/main/CH06_01_autoencodeur_MNIST.ipynb) |
| Reconnaissance de voyelles | `CH07_01_reconnaissance_voyelles.ipynb` | [Ouvrir dans Colab](https://colab.research.google.com/github/pedagogie-ia-marc-lemaire/neurone-robot-qui-chante/blob/main/CH07_01_reconnaissance_voyelles.ipynb) |
| Génération de sons par diffusion (couches Dense) | `CH08_01_diffusion_dense.ipynb` | [Ouvrir dans Colab](https://colab.research.google.com/github/pedagogie-ia-marc-lemaire/neurone-robot-qui-chante/blob/main/CH08_01_diffusion_dense.ipynb) |
| Génération de sons par diffusion (CNN U-Net) | `CH08_02_diffusion_CNN_UNet.ipynb` | [Ouvrir dans Colab](https://colab.research.google.com/github/pedagogie-ia-marc-lemaire/neurone-robot-qui-chante/blob/main/CH08_02_diffusion_CNN_UNet.ipynb) |
| TTS minimaliste sur LJSpeech | `CH09_01_TTS_minimaliste_LJSpeech.ipynb` | [Ouvrir dans Colab](https://colab.research.google.com/github/pedagogie-ia-marc-lemaire/neurone-robot-qui-chante/blob/main/CH09_01_TTS_minimaliste_LJSpeech.ipynb) |
| Speaker embedding et similarité vocale | `CH10_01_speaker_embedding_similarite_vocale.ipynb` | [Ouvrir dans Colab](https://colab.research.google.com/github/pedagogie-ia-marc-lemaire/neurone-robot-qui-chante/blob/main/CH10_01_speaker_embedding_similarite_vocale.ipynb) |

## Les données

- **Chapitres 5 et 6** : le jeu de données MNIST est téléchargé automatiquement.
- **Chapitres 7 et 8** : enregistrez vos propres voyelles (A, I, U) dans le dossier `Data_Voyelles` de votre Google Drive. Sans ce dossier, les notebooks utilisent les enregistrements d'exemple du dossier `data/Data_Voyelles` de ce dépôt.
- **Chapitre 9** : le corpus LJSpeech est téléchargé automatiquement (environ 2,6 Go).
- **Chapitre 10** : placez vos propres enregistrements de voix dans le dossier `VoixTest` de votre Google Drive (un sous-dossier par personne). Sans ce dossier, le notebook utilise les quatre voix d'exemple du dossier `data/VoixTest` de ce dépôt : la voix de l'auteur (clonée) et trois voix de synthèse, toutes générées avec ElevenLabs.

## Conseil

Exécutez les cellules dans l'ordre, de haut en bas. Pour les chapitres 8 et 9, l'entraînement est nettement plus rapide avec un GPU : menu *Exécution > Modifier le type d'exécution > GPU*.
