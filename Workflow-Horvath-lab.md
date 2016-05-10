## Biological motivations
The biological motivation for morphological profiling in Horvath group at the Institute for Molecular Medicine Finland (FIMM), University of Helsinki, and at the Hungarian Academy of Sciences is to screen drugs for patient-derived cells and find the most suitable drug or a combination of drugs for individual patient. The collection including over 500 approved and on-trial drugs have been tested for multiple different types of cancers for patient-derived cells and cell lines.

## Image analysis and feature extraction
_Use image analysis software to extract features from images. This results in a data matrix where the rows correspond to cells in the experiment and the columns are the extracted image features._

(How we do it)

## Image quality control
_Flag/remove images that are affected by technical artifacts or segmentation errors._

(How we do it)

## Data cleaning
_Filter out or impute missing values in the data matrix._

(How we do it)

## Normalize features
_Normalize cell features with respect to a reference distribution (e.g. by z-scoring against all DMSO cells on the plate)._

(How we do it)

## Transform features 
_Transform features as appropriate, e.g. log transform._

(How we do it)

## Correct for systematic effects
_Systematic noise such as plate effects need to handled._

(How we do it)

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
