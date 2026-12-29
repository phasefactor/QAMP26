# Changes

This file tracks the major changes made to the materials found in this collection.

## General Changes

For all events:

 - Normalized notebook and resource file filenames.
 - Removed piecemeal `pip install` cells from notebooks and added a single `requirements.txt` file.
 - Changed references to `qc_grader` to `qamp_grader`.
 - Replaced `EstimatorV2` and `SamplerV2` imports with client-side `Estimator` and `Sampler` imports, as described in the [migration guide](https://quantum.cloud.ibm.com/docs/en/guides/migrate-to-client-side-primitives#update-the-imports).
 - Updated references to Qiskit Runtime to refer to IBM Quantum Compute client where applicable.
 - Updated dead links to point to current pages when original is available or to similar resources otherwise.
 - Added the following notice to the end of updated notebooks:
     > Updated as part of the [Modernizing QGSS and Quantum Challenge Notebooks](https://github.com/phasefactor/QAMP26/) project in the 2026 cohort of the [Qiskit Advocate Mentorship Program](https://github.com/qiskit-advocate/qamp-2026) (QAMP).  See [CHANGES.md](https://github.com/phasefactor/QAMP26/blob/main/CHANGES.md) for details of the changes made.
 - Added the following notice to the end of newly created notebooks:
     > Created as part of the [Modernizing QGSS and Quantum Challenge Notebooks](https://github.com/phasefactor/QAMP26/) project in the 2026 cohort of the [Qiskit Advocate Mentorship Program](https://github.com/qiskit-advocate/qamp-2026) (QAMP).  See [CHANGES.md](https://github.com/phasefactor/QAMP26/blob/main/CHANGES.md) for details of the changes made.


## Qiskit Global Summer School (QGSS) 2026

### Lab 0

 - Only Python code will be addressed in this project; Chapter 3 and references to the Qiskit C API have been removed.
 - Unnecessary imports have been removed.
 - Simplified the *Run on Real Quantum Hardware* section's optional noisy simulator code and comments. 

### Lab 1

 - Consolidated imports at the top of the notebook.
 - Simplified the *Running on a Noisy Simulator* section's optional real backend code and comments. 
 
### Lab 2

 - Changed `FakeNighthawk` to `FakeMiami` and `FakeTorino` to `FakeFez` throughout the notebook.
 - Changed `backend_fez` to `backend` in Exercise 1 and removed the backend selection line from the next code cell.
 - Removed mention of `dynamic_reprate_enabled` as a check for dynamic circuit availability.  The is the feature flag for dynamic repetition delays.

### Lab 3

 - Fixed imports for `NoiseLearnerV3` and `NoiseLearnerV3Options`.
 - Removed `shots_per_randomization` from TREX description.  See [*Incompatible changes in the new Estimator*](https://quantum.cloud.ibm.com/docs/en/guides/migrate-to-client-side-primitives#incompatible-changes-in-the-new-estimator).
 - Updates for PEA and PEC now requiring noise models to be learned explicitly and passed to `Estimator`.  See [*Perform explicit noise learning for PEA and PEC*](https://quantum.cloud.ibm.com/docs/en/guides/migrate-to-client-side-primitives?utm_source=chatgpt.com#perform-explicit-noise-learning-for-pea-and-pec).
 - Updated uses of `executor_expectation_values` to correctly use the second value of the tuple as variance instead of standard deviation.  See the [function's documentation](https://qiskit.github.io/qiskit-addon-utils/apidocs/qiskit_addon_utils.exp_vals.html).

### Lab 4a

### Lab 4b

 - Modified notification and code regarding simulator use to include client-side `NoiseLearnerV3`.
 - Modified job retrieval instructions and example code to make more sense.
 - Modified `loss_func_estimator` parameters to avoid potential unexpected behavior caused by `experiment_result` being a mutable type.
 - Updated Exercise 4a to include `resilience_level` explicitly.
 - Updated exercises using PEC to also run noise learning explicitly.  See [migration guide](https://quantum.cloud.ibm.com/docs/en/guides/migrate-to-client-side-primitives#perform-explicit-noise-learning-for-pea-and-pec).

### Lab 4c

 - Removed `sci_solver = solve_sci_batch` since this overwrites the definition from the previous code cell.



## QGSS 2025

### Lab 0

 - Updated code in *Step 3: Execute*.
     - Sampler code added measurements to the circuit that was being re-used by the Estimator code.  Sampler code updated to explicitly copy the circuit before adding measurements.
     - Added a transpilation step to the Estimator code, to match the step is the Sampler code.  This is unnecessary with `AerSimulator`, but demonstrates the more general pattern students should be learning.

### Lab 1

 - Removed unused imports.
 - Clarified comment regarding `AerSimulator(method='statevector')` shots and result contents.
 - Updated content in the dynamic circuits section.
 - Removed instructions for enabling experimental dynamic circuit features on real backends.

### Lab 2

 - Removed references to retired backends (`ibm_brisbane`, `ibm_sherbrooke`, and `ibm_torino`), added imports for fake backends, and updated code to use fake backends.
 - Updated `accumulated_errors()` variable `qubit_layout` to function dynamically and not depend on the global variable `n` being properly set.  The bonus section does **not** properly set `n`.
 - Updated several places to prevent potential throwing `KeyError` from assuming dictionary keys exist.

### Lab 3

 - Removed references to retired backends (`ibm_brisbane`, `ibm_sherbrooke`, and `ibm_torino`), added imports for fake backends, and updated code to use fake backends.
 - Added several extra cells to the beginning of the bonus sections. Original notebook assumed the retired `ibm_torino` backend, but changing this to use a modern backend may require changes to the circuit layout.








## Quantum Developer Conference 2024

In all notebooks:

 - Removed event feedback submission code and references to submitting feedback.
 - Removed references to in-person conference activities.
 - Removed references to leaderboard for scored exercises.

### Days 1A, 1B, 2A, and 2B

 - Embedded images into notebook to reduce file dependencies.

### Day 1A
 - Converted `functions-overview.svg` to PNG.  Jupyter Lab was not handling the SVG well and all other images are PNG.

### Day 1B

 - `qiskit_addon_sqd.fermion.flip_orbital_occupancies` is no longer needed and has been removed, see [v0.10.0 release notes](https://quantum.cloud.ibm.com/docs/en/api/qiskit-addon-sqd/release-notes#0100).

### Day 2A

 - Import for `StochasticSwap` removed since it was removed from the Qiskit API; see [v2.0 release notes](https://quantum.cloud.ibm.com/docs/en/api/qiskit/release-notes/2.0#transpiler-upgrade-notes).




## QGSS 2024

Made copyright message static markdown in all lab notebooks.

### Lab 1

 - Replaced deprecated `QFT` class with a function that mimics the behaviour necessary to complete the lab.
 - Added `Sampler` as an import and updated `noisy_sim()` to use it instead of the V1 style `backend.run()` syntax.

### Lab 2

 - Consolidated imports at the top of the notebook.
 - Removed import of `lmfit` and added import for `curve_fit` from `scipy.optimize`.  Modified relevant curve fitting cells to use `curve_fit`.
 - Added code to list available backends to exercise 1.
 - Changed `num_evs_expected += np.prod(estimator_pubs[0].shape)` to `num_evs_expected += np.prod(pub.shape)`.  Both would work, since all the PUBs *should* be the same shape, but this seems more correct.

### Lab 3

 - Consolidated imports at the top of the notebook.
 - Replaced deprecated `EfficientSU2` class with `efficient_su2` circuit construction function.
 - Removed deprecated `EstimatorOptions.optimization_level` option.

### Lab 4

 - Added event title to notebook.
 - Consolidated imports at the top of the notebook.




## QC 2024

### Lab 0
 - Removed introductory discussion of Qiskit v1.0, links to old Quantum Experience site, progress tracker, and fixed typos.


### Lab 1

 - Removed import from SciPy implementation module and added the correct public API import.
 - Fixed links to Qiskit primitives documentation.
 - Replacing references to Qiskit 1.0

### Lab 2
 - Removed references to `CXCancellation` pass since it was replaced by `InverseCancellation`; see [v2.0 release notes](https://quantum.cloud.ibm.com/docs/en/api/qiskit/release-notes/2.0).

### Lab 3

 - Replaced original four notebooks with a notebook describing the current status of each of the beta features.

### Lab 4

 - Removed `utils.py` because it appears to be unused in the notebook.
 - Inlined the two `.npy` file dependencies.
 - Removed references to Qiskit v1.0 and primitives as "new".
 - Modified explanatory text and backend selection code in *Part 3* to make it easier to run the recommended code.

### Lab Bonus

 - Changed hardcoded backends `ibm_osaka` and `ibm_kyoto` to `FakeOsaka` and `FakeKyoto`, because those backends have been retired.
 - Modified explanatory text and backend selection code in *Final step* to make it easier to run the recommended code.