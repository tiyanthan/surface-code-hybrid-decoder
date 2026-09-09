# Regenerated surface-code simulation datasets

Created: 2026-09-09T18:42:17.851817+00:00
Source: 05_Final_Fair_Decoder_Comparison(6).ipynb
Source notebook SHA-256: 55ab007108766486250dcf760e972edf360a59d6515fbe7fc898aca66f393126

## Provenance
The original supplied notebook generated arrays in memory and did not export them.
This archive was regenerated using its circuit, seed and shot-count settings.
It is not a recovered archive of the exact data used for the reported experiments.
Share the original experiment notebook and its saved results with this archive.
Do not replace reported results with regenerated data without re-evaluating the decoders.

## Contents
- final_comparison: 36 files; train/test, 10,000 shots each, 18 configurations.
- nn_threshold_validation: 36 files; train 10,000 / validation 5,000, 18 configurations.
- hybrid_routing_diagnostic: 3 files; validation 10,000, p=0.005.
- hybrid_threshold_search: 6 files; train 10,000 / validation 5,000, p=0.005.
- hybrid_sensitivity: 36 files; train 10,000 / validation 5,000, 18 configurations.
- circuits: 18 generated Stim circuit files.
- manifest.csv: roles, parameters, seeds, shapes, label counts and file checksums.
- metadata.json: full provenance, generation settings and environment.
- requirements.txt: software versions used for this export, not for NN training.

Total: 117 raw NPZ datasets, 975,000 shots. Data from exploratory notebooks 01-04
and the 100-shot setup check are outside this archive's scope. The timing code
uses the same generation settings as final_comparison, so those are not duplicated.

## Data dictionary
Each NPZ contains X (uint8, shots x detectors) and y (uint8, shots).
X columns are detector/detection-event bits in Stim order.
y is the sampled logical-observable flip bit for observable 0: 1 means a flip.
Labels are ground truth from the simulator, not decoder predictions or failure flags.
Distances 3, 5 and 7 have 24, 120 and 336 detectors respectively.
Distance, rounds, p, seed and provenance are also stored in each NPZ.

## Reuse
```python
import numpy as np
with np.load('final_comparison/d3_p0.001_train.npz', allow_pickle=False) as data:
    X = data['X'].astype(np.float32)
    y = data['y']
print(X.shape, y.shape)
```
Use train for training, validation for parameter selection and the common test
set for final comparison. No external third-party dataset was downloaded for
these simulations. This export contains no trained models or decoder predictions.

## Reproducibility checks
Final train/test label counts matching the original saved output: 36/36.
Counts that differ: 0/36. Matching counts are only aggregate checks;
they do not prove every detector bit or label is identical to the earlier run.
Every exported array was read back and compared to the newly generated array.

The original notebook recorded Stim 1.16.0, NumPy 2.1.3 and Python 3.13.15.
The current environment is recorded separately in metadata.json. Each dataset
uses a new seeded sampler and one full-batch sampling call, matching the source.
Stim results can differ across versions, hardware SIMD capabilities and call
patterns despite using the same seed. Keep this archive labelled regenerated.
Official documentation:
https://github.com/quantumlib/Stim/wiki/Stim-v1.13-Python-API-Reference#stim.Circuit.compile_detector_sampler

## Sharing
Upload this ZIP to an approved storage location, grant the supervisor viewing
access and include the link with the complete dissertation and original code link.
Suggested description: "Regenerated simulated datasets and generation metadata;
the original experiment notebook with saved outputs is provided separately."
