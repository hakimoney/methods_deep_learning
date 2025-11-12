# Methods Deep Learning

Ce dépôt contient des notebooks Jupyter d’expérimentations en deep learning, notamment sur les RNN/LSTM et les GAN.

## Notebooks
- `RNN_test_with_LSTM.ipynb` — tests d’un modèle RNN avec LSTM (séries temporelles / séquences).
- `GAN_test.ipynb` — expérimentation d’un GAN (génération d’images ou données synthétiques).

## Prérequis
- Python 3.9+
- `pip` (ou `conda`)
- Jupyter (`jupyter lab` ou `jupyter notebook`)

## Installation (environnement virtuel)
Sous Windows (PowerShell) :

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -U pip
pip install jupyter numpy pandas matplotlib seaborn scikit-learn tqdm
# Choisir un framework (selon le notebook) :
# Option PyTorch (adapter selon votre CUDA/GPU) :
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
# Option TensorFlow (CPU) :
pip install tensorflow
```

Sous macOS/Linux :

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
pip install jupyter numpy pandas matplotlib seaborn scikit-learn tqdm
# PyTorch (voir site officiel pour la commande adaptée à votre CUDA/MPS)
pip install torch torchvision torchaudio
# ou TensorFlow (CPU)
pip install tensorflow
```

Remarque : adaptez l’installation de PyTorch à votre GPU/CUDA. Consultez la page officielle pour la bonne commande si vous utilisez le GPU.

## Lancer les notebooks

```bash
jupyter lab
# ou
jupyter notebook
```

Ouvrez ensuite `RNN_test_with_LSTM.ipynb` ou `GAN_test.ipynb` et exécutez les cellules dans l’ordre.

## Conseils de reproductibilité
- Fixer les graines aléatoires (NumPy/PyTorch/TensorFlow) dans le premier bloc.
- Documenter les hyperparamètres (batch size, lr, epochs) au début du notebook.
- Sauvegarder les résultats (courbes, métriques) dans un dossier `outputs/`.

## Organisation suggérée

```
.
├─ RNN_test_with_LSTM.ipynb
├─ GAN_test.ipynb
├─ data/          # données brutes ou prétraitées (gitignored)
├─ outputs/       # figures, checkpoints, logs (gitignored)
└─ README.md
```

## Licence
MIT (à adapter si besoin).

