A rough draft for a typical data analysis workflow for morphological profiling is outlined below. Prior to the hackathon, attendees will be asked to contribute to this outline, which will then provide a structure for the event.

* **Image analysis and feature extraction**
 * Use image analysis software to extract features from images
* **Data cleaning**
 * Measurements may contain invalid values – handle them appropriately
* **Normalize features**
 * Normalize cell features with respect to a reference distribution (e.g. by z-scoring against all DMSO cells on the plate)
* **Transform features** 
 * Transform features so that their distributions are standard - e.g. Gaussian
* **Correct for systematic effects**
 * Systematic noise such as plate effects need to handled. 
 * First test if such an effect exists, then correct for it using methods such as median polish
* **Select features**
 * Select features that are most informative, based on some appropriate criterion
 * For instance, filter features based on their reproducibility across replicates
* **Create per-well profiles** 
 * Aggregate single-cell data from each well to create a per-well morphological profile. This is typically done by computing the median across all cells in the well, per feature.
 * Other approaches include methods to first identify sub-populations, then construct a profile by counting the number of cells in each sub-population
* **Measure similarity between profiles**
 * An appropriate similarity metric is crucial to the downstream analysis. Pearson correlation and Euclidean distance are the most common metrics used