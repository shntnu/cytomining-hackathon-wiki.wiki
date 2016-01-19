A typical data analysis workflow for morphological profiling is outlined below. Prior to the hackathon, attendees will be asked to contribute to this outline, which will then provide a structure for the event.

* Image analysis and feature extraction
 * Use image analysis software to extract features from images
 * Input: Images
 * Output: Single-cell measurements
* Data cleaning
 * Measurements may contain invalid values – handle them appropriately
 * Input: Single-cell measurements
 * Output: Single-cell measurements (cleaned up)
* Normalize features
 * Normalize cell features with respect to a reference distribution (e.g. by z-scoring against all DMSO cells on the plate)
 * Input: Single-cell measurements (cleaned up)
 * Output: Normalized single-cell measurements