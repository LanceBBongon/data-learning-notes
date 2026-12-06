# Data Learning Notes

A ready-to-go environment for learning data work in Python (pandas, NumPy, matplotlib, seaborn, scikit-learn, Jupyter). Run it in GitHub Codespaces, or locally with plain Python.

## Open in GitHub Codespaces (in the browser)
1. On the repo page, click **Code → Codespaces → Create codespace on main**.
2. Wait for setup to finish (packages install automatically).
3. Open `notebooks/01_getting_started.ipynb`. If asked for a kernel, choose **Python 3.12 (data)** or `/usr/local/bin/python` (not `/usr/bin/python3`), then run the cells.

## Run locally (plain Python)
```bash
git clone https://github.com/LanceBBongon/data-learning-notes.git
cd data-learning-notes
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

## Layout
- `.devcontainer/` – container setup used by Codespaces
- `notebooks/` – learning notebooks
- `data/` – small datasets (`sample.csv` to start)
- `requirements.txt` – Python packages; add more here and rebuild the codespace
