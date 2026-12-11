# Changes

This file tracks the major changes made to the materials found in this collection.

## General Changes

For all events:

 - Notebooks and resource files have had their filenames normalized.
 - A single `requirements.txt` file has been added; piecemeal `pip install` code in each notebook has been removed.
 - References to `qc_grader` have been changed to `qamp_grader`.
 - Client side `Estimator` and `Sampler` imports used instead of `EstimatorV2` and `SamplerV2`, per [migration guide](https://quantum.cloud.ibm.com/docs/en/guides/migrate-to-client-side-primitives#update-the-imports).
 - Server-side [`NoiseLearner`](https://quantum.cloud.ibm.com/docs/en/api/qiskit-ibm-runtime/noise-learner-noise-learner) changed to client-side [`NoiseLearnerV3`](https://quantum.cloud.ibm.com/docs/en/api/qiskit-ibm-runtime/executor-noise-learner-noise-learner-v3), per [migration guide](https://quantum.cloud.ibm.com/docs/en/guides/migrate-to-noise-learner-v3).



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


### 2024 QDC

In all notebooks:

 - Removed event feedback submission code and references to submitting feedback.
 - Removed references to in-person conference activities.
 - Removed references to leaderboard for scored exercises.

#### Day 1A

 - Embedded images into notebook to reduce file dependencies.
 - Converted `functions-overview.svg` to PNG.  Jupyter Lab was not handling the SVG well and all other images are PNG.

#### Day 1B

 - Embedded images into notebook to reduce file dependencies.
 - `qiskit_addon_sqd.fermion.flip_orbital_occupancies` is no longer needed and has been removed, see [v0.10.0 release notes](https://quantum.cloud.ibm.com/docs/en/api/qiskit-addon-sqd/release-notes#0100).

#### Day 2A

 - Import for `StochasticSwap` removed since it was removed from the Qiskit API; see [v2.0 release notes](https://quantum.cloud.ibm.com/docs/en/api/qiskit/release-notes/2.0#transpiler-upgrade-notes).
 - Embedded images into notebook to reduce file dependencies.

#### Day 2B

 - Embedded images into notebook to reduce file dependencies.



### 2024

#### Lab 1

 - Removed import from SciPy implementation module and added the correct public API import.

#### Lab 4

 - Removed `utils.py` because it appears to be unused in the notebook.
 - Inlined `np.array()` calls and removed the `.npy` file dependencies. 
