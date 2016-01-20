A rough draft for a typical data analysis workflow for morphological profiling is outlined below. Prior to the hackathon, attendees will be asked to contribute to this outline, which will then provide a structure for the event.

## Image analysis and feature extraction
Use image analysis software to extract features from images. This results in a data matrix where the rows correspond to cells in the experiment and the columns are the extracted image features.

Examples:
* CellProfiler is used to extract features in (Gustafsdottir 2013), (Wawer 2014), and (Singh 2015)
* EBImage is used to extract features in (Fischer 2015)
 
## Data cleaning
Filter out or impute missing values in the data matrix. 

Examples:
* In (Singh 2015), rows containing a missing value were removed from the data matrix

## Normalize features
Normalize cell features with respect to a reference distribution (e.g. by z-scoring against all DMSO cells on the plate)

Example"
* In (Singh 2015), for each feature, the median and median absolute deviation were calculated across all untreated cells within a plate; feature values for all the cells in the plate were then normalized by subtracting the median and dividing by the median absolute deviation (MAD) times 1.4826. Features having MAD = 0 in any plate were excluded.

## Transform features 
Transform features so that their distributions are standard - e.g. Gaussian

## Correct for systematic effects
Systematic noise such as plate effects need to handled. 
First test if such an effect exists, then correct for it using methods such as median polish

## Select features
Select features that are most informative, based on some appropriate criterion
For instance, filter features based on their reproducibility across replicates

## Create per-well profiles 
Aggregate single-cell data from each well to create a per-well morphological profile. This is typically done by computing the median across all cells in the well, per feature.
Other approaches include methods to first identify sub-populations, then construct a profile by counting the number of cells in each sub-population

## Measure similarity between profiles
An appropriate similarity metric is crucial to the downstream analysis. Pearson correlation and Euclidean distance are the most common metrics used

---

## References
* Singh, S. et al. [Morphological Profiles of RNAi-Induced Gene Knockdown Are Highly Reproducible but Dominated by Seed Effects.](http://dx.doi.org/10.1371/journal.pone.0131370) PLoS One 10, e0131370 (2015).
* Wawer, M. J. et al. [Toward performance-diverse small-molecule libraries for cell-based phenotypic screening using multiplexed high-dimensional profiling.](http://dx.doi.org/10.1073/pnas.1410933111) Proc. Natl. Acad. Sci. U. S. A. 111, 10911–10916 (2014).
* Gustafsdottir, S. M. et al. [Multiplex cytological profiling assay to measure diverse cellular states.](http://dx.doi.org/10.1371/journal.pone.0080999) PLoS One 8, e80999 (2013).
* Fischer, B. et al. [A map of directional genetic interactions in a metazoan cell.](http://elifesciences.org/content/4/e05464.full). Elife 4, (2015).
