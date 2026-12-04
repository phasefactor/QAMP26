# Changes

This file tracks the major changes made to the materials found in this collection.

## General Changes

For all events:

 - Notebooks and resource files have had their filenames normalized.
 - A single `requirements.txt` file has been added; piecemeal `pip install` code in each notebook has been removed.
 - References to `qc_grader` have been changed to `qamp_grader`.
 - Client side `Estimator` and `Sampler` imports used instead of `EstimatorV2` and `SamplerV2`, per [migration guide](https://quantum.cloud.ibm.com/docs/en/guides/migrate-to-client-side-primitives#update-the-imports).




## Summer Schools



### QGSS 2026

#### Lab 0

- Only Python code will be addressed in this project; Chapter 3 and references to the Qiskit C API have been removed.
- Unnecessary imports have been removed.

#### Lab 1

#### Lab 2

#### Lab 3

 - Fixed imports for `NoiseLearnerV3` and `NoiseLearnerV3Options`.

#### Lab 4a

#### Lab 4b

#### Lab 4c



### QGSS 2024

Made copyright message static markdown in all lab notebooks.

#### Lab 2

 - Imports consolidated at the top of the notebook.
 - Import of `lmfit` has been removed; import for `cirve_fit` from `scipy.optimize` added and relevant curve fitting cells modified to use `curve_fit`.

#### Lab 3

 - Imports consolidated at the top of the notebook.

#### Lab 4

 - Imports consolidated at the top of the notebook.









## Challenges

### 2024

#### Lab 1

 - Removed import from SciPy implementation module and added the correct public API import.

#### Lab 4

 - Removed `utils.py` because it appears to be unused in the notebook.
 - Inlined `np.array()` calls and removed the `.npy` file dependencies. 
