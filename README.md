# Slimmc notebooks

Slimmc notebooks provide ready-to-run examples for **Google Colab** and **Binder**.

They demonstrate a complete workflow from a Slimmc model file through simulation to analysis with `pyslimmc`.

The repository is intentionally kept small and simple, with platform-specific directories for Colab and Binder and only a few demonstration notebooks.

The main Slimmc project, documentation, and releases are available at [github.com/sbednarz/slimmc](https://github.com/sbednarz/slimmc).

## Contents

- `colab/slimmc_colab_basic_frp.ipynb` — Google Colab demo; installs Slimmc and `pyslimmc` inside the notebook.
- `binder/slimmc_binder_basic_frp.ipynb` — Binder demo; Slimmc and `pyslimmc` are installed when the Binder environment is built.
- `binder/requirements.txt` and `binder/postBuild` — Binder environment configuration.
