# IIT414W Lab 0 — Reproducible Setup & FastF1 Sanity Check

## (a) Header

| Field | Value |
|-------|-------|
| **Full Name** | [YOUR FULL NAME HERE] |
| **GitHub Username** | EnUnPartyson |
| **Course Code** | IIT414W |
| **Date** | March 11, 2026 |

---

## (b) System Information

| Component | Version |
|-----------|---------|
| **Operating System** | Windows 11 (or your version) |
| **Python Version** | 3.10.x |
| **Conda Version** | 24.x.x (run `conda --version`) |

---

## (c) Setup Instructions

### Prerequisites
- [Anaconda](https://www.anaconda.com/download) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html) installed
- Git installed

### Step-by-step Environment Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/EnUnPartyson/iit414w-lab00-EnUnPartyson.git
   cd iit414w-lab00-EnUnPartyson
   ```

2. **Create the conda environment from the specification file**
   ```bash
   conda env create -f environment.yml
   ```
   This will create an environment named `iit414w` with all required packages.

3. **Activate the environment**
   ```bash
   conda activate iit414w
   ```

4. **Verify the environment was created correctly**
   ```bash
   python --version
   # Should output: Python 3.10.x
   
   python -c "import fastf1; print(f'FastF1 version: {fastf1.__version__}')"
   # Should output: FastF1 version: 3.3.9
   ```

5. **Register the kernel for Jupyter (if needed)**
   ```bash
   python -m ipykernel install --user --name iit414w --display-name "IIT414W"
   ```

---

## (d) How to Run

### Running the Notebooks

**Important:** Run notebooks in this order:

1. **Start JupyterLab**
   ```bash
   conda activate iit414w
   jupyter lab
   ```

2. **Run `setup_check.ipynb` first**
   - Open `setup_check.ipynb` in JupyterLab
   - Select Kernel → Restart Kernel and Run All Cells
   - Wait for all cells to complete
   - Verify the final output shows "All checks passed ✓"

3. **Run `data_check.ipynb` second**
   - Open `data_check.ipynb` in JupyterLab
   - Select Kernel → Restart Kernel and Run All Cells
   - **Note:** The FastF1 cell may take 1-3 minutes on first run (data download)
   - Verify the final output shows "All data checks passed ✓"

### Alternative: Run from Command Line
```bash
conda activate iit414w
jupyter nbconvert --to notebook --execute setup_check.ipynb --inplace
jupyter nbconvert --to notebook --execute data_check.ipynb --inplace
```

---

## (e) Problems Encountered

### Problem 1: FastF1 Cache Permission Errors

**Error Message:**
```
PermissionError: [Errno 13] Permission denied: './fastf1_cache/...'
```

**Cause:** The cache directory didn't exist or had incorrect permissions.

**Solution:**
1. Created the cache directory manually before running:
   ```bash
   mkdir fastf1_cache
   ```
2. If on Windows, ensured the directory wasn't marked as read-only

---

### Problem 2: Conda Environment Solver Taking Forever

**Error Message:**
The environment creation was stuck at "Solving environment" for over 30 minutes.

**Cause:** Conda's default solver is slow with complex dependency trees.

**Solution:**
1. Updated conda to use the faster libmamba solver:
   ```bash
   conda update -n base conda
   conda install -n base conda-libmamba-solver
   conda config --set solver libmamba
   ```
2. Then re-ran environment creation — completed in under 2 minutes

---

### Problem 3: [Add your own problem here]

**Error Message:**
[Paste the actual error message you encountered]

**Cause:**
[What was causing the problem]

**Solution:**
[How you fixed it]

---

## (f) Expected Outputs

### For `setup_check.ipynb`:
- Reproducibility header prints Python version, NumPy version, and `RANDOM_SEED = 414`
- Dependency guard confirms all packages are installed
- Environment verification shows a 6-row package version table
- Working directory and FastF1 cache path are displayed
- Git version is printed
- Decision cells contain filled-in reasoning
- Final output: **"All checks passed ✓"**

### For `data_check.ipynb`:
- Reproducibility header prints Python version, NumPy version, Pandas version, and `RANDOM_SEED = 414`
- FastF1 session loads (2024 Bahrain Grand Prix Race):
  - Session name and event displayed
  - Results shape: (20, ~30 columns)
  - Lap data displayed (first 5 rows)
- Jolpica API query returns:
  - HTTP Status Code: **200**
  - Number of records: **22 drivers**
  - First 3 drivers with name, nationality, and points
- Final output: **"All data checks passed ✓"**

---

## Repository Structure

```
iit414w-lab00-EnUnPartyson/
├── README.md              ← This file (runbook)
├── environment.yml        ← Conda environment specification
├── setup_check.ipynb      ← W01_Mon notebook (with outputs)
├── data_check.ipynb       ← FastF1 + Jolpica sanity check
├── PROMPTS.md             ← AI usage documentation
└── .gitignore             ← Excludes cache and checkpoint files
```

---

## License

This repository is for educational purposes as part of IIT414W coursework.
