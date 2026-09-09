# Hybrid and Comparative Analysis of MWPM and Neural Network Decoders for Surface Code Quantum Error Correction

MSc Computer Science dissertation, University of Portsmouth.

**Author:** Tiyanthan Sivapaskaranathan (UP2532881)
**Supervisor:** Dr Fahad Ahmad

## Overview

Four decoder configurations are compared on identical held-out syndrome data:

- **MWPM** — minimum-weight perfect matching (PyMatching)
- **Neural network** — feedforward MLP logical classifier (PyTorch)
- **Hybrid V1** — fixed routing threshold
- **Hybrid V2** — distance-dependent thresholds

Each syndrome is routed to MWPM or to the neural network according to its
syndrome Hamming weight. Code distances d = 3, 5, 7 and six physical error
rates from 0.001 to 0.04, with 10,000 syndromes per configuration.

## Structure


notebooks/   01-04 development, 05 final experiment, 06 dataset export
results/     result CSVs, confidence intervals, timing, environment record
figures/     figures used in Chapter 5
data/        simulated syndrome datasets and Stim circuits

## Reproducing

pip install -r requirements.txt

Then run notebooks/05_Final_Fair_Decoder_Comparison.ipynb end to end.
Error results are deterministic under the recorded seeds. Timing results
are hardware dependent and will differ on a different machine.

## Data provenance

The datasets were regenerated deterministically from the seeds and circuit
settings recorded in notebook 05, not copied from the original session.
Because generation is fully seeded, the data is identical to that used for
the reported results. Recomputing MWPM directly on the archived test sets
reproduces the reported logical error rates exactly.
