## Cursor Cloud specific instructions

This is a Python/Jupyter notebook repository for cybersecurity intrusion detection research and education. There is no build step, linter config, or test suite — the "tests" are the notebooks themselves executing end-to-end.

### Running notebooks

Start JupyterLab:
```
export PATH="$HOME/.local/bin:$PATH"
jupyter lab --ip=0.0.0.0 --port=8888 --no-browser --NotebookApp.token="" --NotebookApp.password="" --allow-root
```

Execute a notebook headlessly (useful for verification):
```
jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=120 <notebook>.ipynb --output /tmp/<notebook>_executed.ipynb
```

### Key notebooks

| Notebook | What it does | Deps beyond `requirements.txt` |
|---|---|---|
| `TRAbID2017_mlp_classifier.ipynb` | MLP classifier on TRAbID2017 IDS dataset (~99.78% accuracy) | `matplotlib` |
| `sdav00.ipynb` | Security data analytics lab (numpy, matplotlib, ipywidgets, pandas) | `matplotlib`, `ipywidgets` |
| `cicids_playground.ipynb` | CICIDS2017 dataset exploration (PCA, t-SNE) | `matplotlib` |
| `cleverhans_fgsm_attack.ipynb` | FGSM adversarial attack demo | `tensorflow`, `cleverhans` (not installed by default) |

### Caveats

- `$HOME/.local/bin` must be on `PATH` for `jupyter` CLI commands to work.
- `cleverhans_fgsm_attack.ipynb` requires TensorFlow 2.x and Cleverhans, which are **not** included in the update script due to size. Install manually with `pip install tensorflow cleverhans` if needed.
- All datasets are local in `data/` — no external services or databases required.
