# Modernizing QGSS and Quantum Challenge Notebooks

*This project is part of the [Qiskit Advocate Mentorship Program](https://github.com/qiskit-advocate/qamp-2026) (QAMP) 2026 cohort, with [faf-zurich](https://github.com/faf-zurich) as mentor.*

The project goal is to update the lab notebooks from previous iterations of Qiskit Global Summer School and Quantum Challenge events to the current Qiskit API.

The lab notebooks from previous Qiskit Global Summer School and Quantum Challenge events are great educational resources and represent many hours of effort from the authors and contributors. However, most of them no longer run properly in modern Qiskit environments. This prevents the community from using these notebooks as learning materials, and causes confusion for newcomers to Qiskit trying to use the older materials.


## Goal

The goal of this project is to make the notebooks from prior IBM Quantum events suitable for broader use as educational materials.  This will include:

 - Updating the notebooks to run under the targeted versions of Python, Qiskit, and required dependencies.
 - Ensuring the notebooks run with no errors and as few deprecation warnings as possible.
 - Removing or adapting time-sensitive and event-specific content while preserving as much of the original material as possible. 

The original authors' content will be maintained as much as possible.  Fixing typos and obvious errors is inside the scope of the project, but the primary focus is on updating code and code-related text to match the target version's API.  Editorial changes to the exposition style and pedagogical approach of the notebooks are *not* part of the project.  Time- or event-specific content that might be confusing if the notebooks are used as materials in a class will be adapted while preserving as much of the original material as possible. 

The target versions for software used in this project are listed below.  The Qiskit and IBM Quantum Compute client target versions were chosen because they were the current versions at the start of the project.  Python 3.14 was selected instead of 3.15 because several dependencies of `ffsim` do not support 3.15 at this time. 

| Name                       | Version |
| :------------------------- | ------: |
| Qiskit                     |  2.6.2  |
| IBM Quantum Compute client |  0.52.1 |
| Python                     |  3.14   |



## Installation

These instructions assume that `git` and Python version 3.14 are installed and, on Linux or macOS, that `python` is the Python 3.14 executable.  

On Linux or Mac:
```
git clone https://github.com/phasefactor/QAMP26.git
cd QAMP26
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

On Windows (PowerShell):
```
git clone https://github.com/phasefactor/QAMP26.git
cd QAMP26
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```



## Progress

After importing the notebooks from their original repositories there will be several stages to update them.

### Normalization Pass

A quick pass to do the following:

- Normalize filenames and directory structure of notebooks and resource files.
- Remove `pip install` and API/CRN cells in each notebook.  These cells will be redundant if installation instructions are followed.

### Imports

- Check imports to ensure they are all installed by `requirements.txt`.
- Ensure conformance with Qiskit [developer guide](https://github.com/Qiskit/qiskit/blob/main/docs/devguide/deprecation.md#what-is-the-public-interface):
  > As a rule of thumb, if you are using Qiskit, you should import objects from the highest-level package that exports that object.
- Sort imports based on PEP 8 and Qiskit’s Ruff configuration, with minor deviation to improve readability.
- Add stubs for grader functions.  The `qc_grader` module does not work for historical events.

### Update Pass

 - Update outdated code or exposition describing outdated code to reflect the current Qiskit API.
 - Limited edits to avoid unnecessary dependencies, e.g. two cells in QGSS 2024 Lab 2 were modified to use `scipy.optimize.curve_fit` instead of installing `lmfit`, since SciPy is already a dependency.
 - Remove or adapt references to event leaderboards, "newly" released features that are now several years old, and similar content.

### Solutions

 - Solve all updated notebooks.  This will validate that the new code actually works.
     - Solved notebooks and `JSONEncoder` exports for their job results will be included in the repository.

### Grader

 - Re-implement the interactive `qc_grader` grader functions.



|      Event     |   Added   | Normalize |  Imports  |  Updates  |  Solution |   Grader  |
| :------------- | :-------: | :-------: | :-------: | :-------: | :-------: | :-------: |
| QGSS 2026      | &#129001; | &#129001; | &#129001; | &#129000; |           |           |
| QGSS 2025      | &#129001; | &#129001; | &#129001; | &#129000; |           |           |
| QDC 2024       | &#129001; | &#129001; | &#129001; | &#129000; |           |           |
| QGSS 2024      | &#129001; | &#129001; | &#129001; | &#129001; |           |           |
| QC 2024        | &#129001; | &#129001; | &#129001; | &#129001; |           |           |
| QGSS 2023      | &#129001; |           |           |           |           |           |
| QC 2023 Spring | &#129001; |           |           |           |           |           |
| QC 2022 Fall   | &#129001; |           |           |           |           |           |
| QGSS 2022      | &#129001; |           |           |           |           |           |
| QC 2022 Spring | &#129001; |           |           |           |           |           |
| QC 2021 Fall   | &#129001; |           |           |           |           |           |
| QC 2021 Africa | &#129001; |           |           |           |           |           |
| QGSS 2021      | &#129001; |           |           |           |           |           |
| QGSS 2020      | &#129001; |           |           |           |           |           |
| QC 2020        | &#129001; |           |           |           |           |           |

&#129001; indicates complete, &#129000; indicates partially complete, and &#128997; has been omitted for my sanity.





## Sources

Below are the original source repositories for the materials presented here.

### Summer Schools

|  Year  |  URL  | 
| :----: | :---- |
| 2026   | https://github.com/qiskit-community/qgss-2026                                                        |
| 2025   | https://github.com/qiskit-community/qgss-2025                                                        |
| 2024   | https://github.com/qiskit-community/qgss-2024                                                        |
| 2023   | https://github.com/qiskit-community/qgss-2023                                                        |
| 2022   | https://github.com/Qiskit/platypus/tree/main/notebooks/summer-school/2022                            |
| 2021   | https://github.com/Qiskit/platypus/tree/main/notebooks/summer-school/2021                            |
| 2020   | https://github.com/qiskit-community/intro-to-quantum-computing-and-quantum-hardware/tree/master/labs |

### Quantum Challenges

|     Year     |  URL  | 
| :----------- | :---- |
| 2024 QDC     | https://github.com/qiskit-community/qdc-challenges-2024               |
| 2024         | https://github.com/qiskit-community/ibm-quantum-challenge-2024        |
| 2023 Spring  | https://github.com/qiskit-community/ibm-quantum-challenge-spring-2023 |
| 2022 Fall    | https://github.com/qiskit-community/ibm-quantum-challenge-fall-22     |
| 2022 Spring  | https://github.com/qiskit-community/ibm-quantum-spring-challenge-2022 |
| 2021 Fall    | https://github.com/qiskit-community/ibm-quantum-challenge-fall-2021   |
| 2021 Africa  | https://github.com/qiskit-community/ibm-quantum-challenge-africa-2021 |
| 2020         | https://github.com/qiskit-community/IBMQuantumChallenge2020           |



## License

This repository retains the Apache-2.0 license inherited from the individual QGSS and Challenge repositories.

