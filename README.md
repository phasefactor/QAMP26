# Modernizing QGSS and Quantum Challenge Notebooks

*This project is part of the [Qiskit Advocate Mentorship Program](https://github.com/qiskit-advocate/qamp-2026) (QAMP) 2026 cohort.*

The project goal is to update the lab notebooks from previous iterations of Qiskit Global Summer School and Quantum Challenge events to the current Qiskit API.

The lab notebooks from previous Qiskit Global Summer School and Quantum Challenge events are great educational resources and represent many hours of effort from the authors and contributors. However, most of them no longer run properly in modern Qiskit environments. This prevents the community from using these notebooks as learning materials, and causes confusion for newcomers to Qiskit trying to use the older materials.


## Goal

The goal of this project is to update the Python notebooks from each of the events to run with under current versions of Python, Qiskit, the relevant Qiskit Ecosystem, and other modules.  The "current" versions as of the start of this project are listed below.

| Name                       | Version |
| :------------------------- | ------: |
| Qiskit                     |  2.6.2  |
| IBM Quantum Compute client |  0.52.1 |
| Python                     |  3.14   |

Python 3.14 was selected since prior versions of Python are either end of life or no longer receiving bug fixes.  As of the start date of the project, Python 3.15 is not supported by several dependencies of `ffsim`.


## Progress

After importing the notebooks from their original repositories there will be several stages to update them:

|      Event     |   Added   | Normalize |  Imports  |  Updates  |  Solution |   Grader  |
| :------------- | :-------: | :-------: | :-------: | :-------: | :-------: | :-------: |
| QGSS 2026      | &#129001; | &#129001; | &#129001; |           |           |           |
| QGSS 2025      | &#129001; | &#129001; | &#129001; |           |           |           |
| QDC 2024       | &#129001; | &#129001; | &#129001; |           |           |           |
| QGSS 2024      | &#129001; | &#129001; | &#129001; | &#129000; |           |           |
| QC 2024        | &#129001; | &#129001; | &#129000; |           |           |           |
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

### Normalization Pass

A quick pass to do the following:

- Normalize filename and location of notebooks and resource files.
- Remove `pip install` and API/CRN cells in each notebook.  These cells are redundant if installation instructions are followed.

### Imports

- Check imports to ensure they are all installed by `requirements.txt`.
- Ensure conformance with Qiskit [developer guide](https://github.com/Qiskit/qiskit/blob/main/docs/devguide/deprecation.md#what-is-the-public-interface):
  > As a rule of thumb, if you are using Qiskit, you should import objects from the highest-level package that exports that object.
- Sort imports based on PEP 8 and Qiskit’s Ruff configuration, with minor deviation to improve readability.
- Add stubs for grader functions.  The `qc_grader` module does not work for historical events.

### Update Pass

Primarily this pass will update any outdated code to use the current Qiskit API.  Exposition in the notebooks be changed in order to reflect API changes, but will generally be left as is.

Limited edits will be made to avoid installing unnecessary modules, e.g. modifying two cells in QGSS 2024 Lab 2 to use `curve_fit` from SciPy to avoid installing `lmfit`.

### Solution

This pass will validate that all code actually works by solving all exercises and running all jobs.  Solved notebooks and `JSONEncoder` exports of the job results will be included in the repository.

### Grader

The final planned stage will be to implement grader functions to replicate the functionality originally provided by `qc_grader`.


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

