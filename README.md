# Skioscope

**Skioscope** is an experimental analysis pipeline for exploring stellar variability and periodic phenomena in light-curve data from NASA’s TESS mission.

The project focuses on:

* automated discovery and download of available TESS light-curve products
* reproducible analysis pipelines for each target (periodograms, inspection artifacts, etc.)
* persistent storage of analysis results and provenance in a SQLite database
* iterative scientific review of targets through repeatable analysis campaigns

Skioscope is designed as an **observatory workbench**, emphasizing traceability, reproducibility, and long-term accumulation of knowledge about each observed target.

Detailed developer and API documentation is generated separately using **Doxygen**.

---

## Quick Start

```bash
# clone repository
git clone <repo-url>
cd skioscope

# create Python environment
python3 -m venv venv
source venv/bin/activate

# install dependencies
pip install -r requirements.txt

# initialize database
python src/init_db.py

# run a baseline analysis campaign
python src/run_baseline_review.py
```

Results, analysis artifacts, and summary metrics will be stored in the project database and associated output directories.

Consult the generated **Doxygen documentation** for detailed descriptions of modules, database schema, and analysis workflows.
