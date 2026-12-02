Brain-Wide Coordination of Motor-Circuit Neurons in C. elegans

A reanalysis of public whole-brain calcium imaging data from the Flavell Lab (MIT).

Author: Hannah Ljubičić · December 2026

Question

In a freely moving worm, do the neurons that drive forward and backward locomotion act as two opposing groups, and is that structure the same in every animal? How low-dimensional is brain-wide activity, and where does the serotonergic neuron NSM fit?

Data

Whole-brain GCaMP recordings from 40 animals (about 16 minutes each, 50–75 identified neuron classes per animal) from Atanas et al. (2023), Brain-wide representations of behavior spanning multiple timescales and states in C. elegans, Cell, doi:10.1016/j.cell.2023.07.035. The data were loaded from the homogenized dataset qsimeon/celegans_neural_data (Simeon et al., 2024).

Methods
Selected the Flavell Lab recordings, averaged left/right neuron pairs into classes and z-scored each trace.
Computed pairwise Pearson correlations between forward (AVB, RIB, RID) and reverse (AVA, AVE, RIM) neurons in every animal.
Averaged correlation matrices across animals for the 65 classes found in at least half of the animals, then grouped them with hierarchical clustering.
Ran PCA in each animal to measure dimensionality and to see which neurons drive the first component.
Key results
Reverse neurons move together. AVA–AVE r = 0.91 ± 0.06 (n = 37 animals); AVA–RIM r = 0.93 ± 0.04 (n = 17).
Forward and reverse neurons are opposed. AVA–AVB r = −0.45 ± 0.18, negative in all 10 animals where both were identified; AVA–RIB r = −0.50 ± 0.15 (n = 18).
Four functional modules: reverse, forward/RID, pharyngeal feeding, and head sensory/movement.
Low-dimensional activity. The first principal component explains 25% ± 4% of variance and the first three explain 53%. Reverse neurons load positively on PC1 and forward neurons negatively.
Serotonergic NSM. NSM groups with pharyngeal feeding neurons, opposes AVA in 37 of 38 animals (r = −0.38 ± 0.17) and changes slowly over minutes. This is consistent with a sustained behavioral state rather than single movements.
Figures

Whole-brain activity in one animal Whole-brain activity in one animal

Pairwise correlations across animals Pairwise correlations across animals

Mean correlation map across 40 animals Mean correlation map

Dimensionality and PC1 loadings PCA

Limitations
Correlation is not causation.
Neuron identification varies across animals (AVB was identified in only 11 of 40), so some estimates rest on few animals.
This dataset version has no behavioral variables, so locomotion is inferred from known neuron roles.
Slow trends can inflate correlations; detrended or high-pass-filtered traces would separate fast motor coupling from slow state changes.
Next steps

Relate these modules to measured behavior (velocity, head curvature, feeding) using the Flavell Lab's own data releases, separate fast and slow timescales, and fit a model that predicts velocity and feeding state from neural activity.

How to run

Open Flavell_lab_reanalysis.ipynb in Google Colab and choose Runtime → Run all. The first run downloads about 670 MB of data.

Requirements: Python 3, datasets, numpy, pandas, matplotlib, scipy, scikit-learn.
