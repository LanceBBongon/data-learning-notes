# Data Learning Notes

A ready-to-go environment for learning data work in Python (pandas, NumPy, matplotlib, seaborn, scikit-learn, Jupyter). It runs the same way in GitHub Codespaces and on your own computer.

## Open in GitHub Codespaces (in the browser)
1. On the repo page, click **Code → Codespaces → Create codespace on main**.
2. Wait for setup to finish (packages install automatically).
3. Open `notebooks/01_getting_started.ipynb`, pick the Python kernel, and run the cells.

## Open locally (VS Code + Docker)
1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and [VS Code](https://code.visualstudio.com/).
2. In VS Code, install the **Dev Containers** extension (`ms-vscode-remote.remote-containers`).
3. Clone the repo: `git clone https://github.com/LanceBBongon/data-learning-notes.git`
4. Open the folder in VS Code, then run **Dev Containers: Reopen in Container** from the Command Palette (Ctrl/Cmd+Shift+P).
5. Open the starter notebook and run it.

## Without Docker (plain Python)
```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

## Layout
- `.devcontainer/` – container setup used by Codespaces and Dev Containers
- `notebooks/` – learning notebooks
- `data/` – small datasets (`sample.csv` to start)
- `requirements.txt` – Python packages; add more here and rebuild the container
