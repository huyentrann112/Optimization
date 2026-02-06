***NOTE: If the code doesn’t run on ur laptop, pls move the .xlsx files to the same directory level as the code folder to ensure that all file paths resolve correctly.***

=== TOPIC: Optimizing Ticket Revenue in Vietnam’s Public Transportation (This project uses Mixed-Integer Linear Programming (MILP) to optimize public transportation ticket revenue in metro and bus systems using data from Hanoi, Vietnam) ===


## 📁 Folder Structure

- `data/version1/`: Data version 1 generated in early testing phase.
- `data/version2_final/`: Updated and final dataset version used in main model.
- `code/Data.ipynb`: Code for generating both data versions from scratch.
- `code/Model_ver1.ipynb`: Model using `data/version1`.
- `code/Model_ver2.ipynb`: Final MILP model using `data/version2_final`.

## 🚀 Workflow Overview

1. `Data.ipynb`:
   - Generates 2 datasets:
     - `version1` for initial exploration
     - `version2_final` for the main analysis  
   - Based on assumed passenger flows and capacity.

2. `Model_ver1.ipynb`:
   - Runs the MILP on `version1` to calibrate parameters and illustrate early findings.  
   - Helps identify why a more realistic dataset is needed.

3. `Model_ver2.ipynb`:
   - Runs the final MILP on `version2_final`.  
   - Produces the key results, charts, and sensitivity analysis reported.

## 🛠 Requirements

- Python ≥ 3.8.  
- Python packages: `pandas`, `numpy`, `matplotlib`, `docplex` (IBM DOcplex for MILP modeling/CPLEX Python API).
- Installation: pip install pandas numpy matplotlib docplex

## 📌 Notes

- Both `version1` and `version2_final` data are discussed in the report; `version2_final` is the more complete dataset used for the main analysis.
- Data was constructed to match real-life metro and bus demand trends in Hanoi.