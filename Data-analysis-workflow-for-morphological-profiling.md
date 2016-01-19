A typical data analysis workflow for morphological profiling is outlined below. Prior to the hackathon, attendees will be asked to contribute to this outline, which will then provide a structure for the event.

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