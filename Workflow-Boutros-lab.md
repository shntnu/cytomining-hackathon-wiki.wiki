**Boutros lab workflow**
## Biological motivations

In our lab we are broadly interested in various aspects of signaling and functional genomics centered mostly around colorectal cancer. Therin, we develop and apply high-throughput methods of gene perturbations in order to study for example the dynamic properties of genetic interactions, resistance mechanisms and cancer vulnerabilities. To this end, we perform arrayed high-content RNAi or drug screens in Drosophila and human cells with various phenotypic readouts, e.g. fluorescent reporters, high-content imaging, luciferase reporter assays.

More details can be found on www.boutroslab.org

## Image analysis and feature extraction

In our arrayed screens we stain with three channels and image 20x tiles/well on an incell2200 analyzer (GE). Acquired images (16-bit, greyscale, 2024x2024 px) are directly piped via glassfiber onto a servercluster, which inline performs all processing steps using the R/Bioconductor packages EBImage, CRimage and FNN. The feature extraction follows a pipeline, roughly adapted from Horn et al. and Fischer et al.. There images are read in, log transformen, normalized and gaussian blurred. From the smoothened images binary maskes are extracted giving nuclear and cell body outline. Objects are expanded from the nuclear outlines in to the cell body mask. Shape features are extracted for each cellular compartement on the outlines, while texture and intensity features are extracted from the raw/untouched images of the corresponding channel.

Single cell data are stored for each feature in each well.

## Image quality control

Extra, boolean features demarking artifact prone images are added to the feature vector. Segementation errors on single cells are excluded by summarizing the feature vectors per well using the mean, trimmend by the 5% quantile along all cell of a well. All fields per well contribute equally to the feature vector for that well, assuming that the show similar numbers of cells.


## Normalize features

Features are normalized according to either the per-plate B-Score approach, if wells contain randomized perturbations, or on the basis of the distribution of the negaitve controls per plate.

## Transform features 

Features are transformed on to a logarithmic scale using the generalized logarithm as outlined in Huber et al. Fischer et al. and scaled using a Z-Score like scaling on the basis of the overall distribution of the entire dataset.

## Correct for systematic effects

Plate effects, such as resulting from cell seeding errors should have been taken care of by the per plate normalization to its negative controls.

## Data cleaning

In out latest project we flagged plates which show pearson correlation of replicates smalleer than 0.6 and/or a Z'-factor smaller than 0.3 between positive and negative controls. Fallging was performed by setting their entire datavector NA.

## Select features / reduce dimensionality
_Select features that are most informative, based on some appropriate criterion, or, perform dimensionality reduction_

(How we do it)

## Create per-well profiles 
_Aggregate single-cell data from each well to create a per-well morphological profile. This is typically done by computing the median across all cells in the well, per feature. Other approaches include methods to first identify sub-populations, then construct a profile by counting the number of cells in each sub-population._

(How we do it)

## Measure similarity between profiles
_An appropriate similarity metric is crucial to the downstream analysis. Pearson correlation and Euclidean distance are the most common metrics used._

(How we do it)

## Downstream analysis / visualization
_Analysis/visualization performed after creating profiles. E.g. clustering, classification, visualization using 2D embeddings, etc._ 

---

## References
* Ref 1
* Ref 2
* ...