# PROMPTS.md — AI Usage Log
# IIT414W · [Your Full Name] · Lab 0

## Summary
AI tools (GitHub Copilot, ChatGPT) were used for debugging specific errors and syntax clarification during setup. All core code was written manually following FastF1 and Jolpica documentation.

---

## Interaction 1: Conda Environment Solver Issue

### 1. Context
Environment creation was hanging at "Solving environment" for over 20 minutes when running `conda env create -f environment.yml`.

### 2. Prompt(s)
"conda env create stuck on solving environment for 30 minutes, how to fix?"

### 3. Relevant Output
Suggested using the libmamba solver:
```bash
conda install -n base conda-libmamba-solver
conda config --set solver libmamba
```

### 4. Validation
Ran the commands and re-attempted environment creation. Completed in under 2 minutes.

### 5. Adaptations
None — used the suggestion as provided.

### 6. Final Decision
**Used** — The fix worked immediately and is a documented conda best practice.

---

## Interaction 2: FastF1 Cache Path Error

### 1. Context
Getting `FileNotFoundError` when trying to enable FastF1 cache.

### 2. Prompt(s)
"fastf1.Cache.enable_cache giving FileNotFoundError, does the folder need to exist first?"

### 3. Relevant Output
"Yes, FastF1 requires the cache directory to exist before enabling. Create it with `os.makedirs('path', exist_ok=True)` or manually create the folder."

### 4. Validation
Created the folder manually and the error disappeared. Also checked FastF1 docs which confirmed this behavior.

### 5. Adaptations
Decided to create the folder manually rather than adding extra code, since .gitignore already excludes it.

### 6. Final Decision
**Used** — Simple fix confirmed by documentation.

---

## Interaction 3: Jolpica API JSON Navigation

### 1. Context
Confused about how to navigate the nested JSON structure returned by the Jolpica API to get driver names.

### 2. Prompt(s)
"how do I access driver name from jolpica api response? the json is deeply nested"

### 3. Relevant Output
```python
standings = data['MRData']['StandingsTable']['StandingsLists'][0]['DriverStandings']
for driver in standings:
    name = driver['Driver']['givenName'] + ' ' + driver['Driver']['familyName']
```

### 4. Validation
Printed the raw JSON structure first with `print(json.dumps(data, indent=2))` to verify the path was correct. Matched the example output.

### 5. Adaptations
Added error handling in case the API structure changes:
```python
if response.status_code == 200:
    # ... process data
else:
    print(f"Error: {response.status_code}")
```

### 6. Final Decision
**Partially used** — Used the navigation path but added my own error handling.

---

## Interaction 4: Gitignore Best Practices

### 1. Context
Unsure what files to include in .gitignore for a Python/Jupyter project.

### 2. Prompt(s)
"what should be in gitignore for python jupyter notebook project"

### 3. Relevant Output
Standard list: `__pycache__/`, `.ipynb_checkpoints/`, `*.pyc`, `.env`, `venv/`, etc.

### 4. Validation
Cross-referenced with GitHub's official Python .gitignore template.

### 5. Adaptations
Added `fastf1_cache/` and `data/` specific to this project's requirements.

### 6. Final Decision
**Partially used** — Combined AI suggestion with GitHub template and project-specific additions.

---

## Non-AI Resources Used
- FastF1 Documentation: https://docs.fastf1.dev/
- Jolpica API (Ergast): https://api.jolpi.ca/ergast/f1/
- Conda Documentation: https://docs.conda.io/
- Course materials: W01_Mon_setup_and_orientation.ipynb
