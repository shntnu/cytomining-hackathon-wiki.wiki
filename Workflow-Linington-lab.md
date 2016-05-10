_**Instructions**: Here is an [[example|Workflow-Carpenter-lab]] of the morphological profiling data analysis workflow followed by the Carpenter lab. Please write down the workflow that you use in your own group, adding new steps if needed. Also, please provide references where relevant. During the hackathon, each group will be allotted 8 minutes to present their workflow._

## Biological motivations
_Biological problems addressed by your group that use morphological profiling and types of perturbations that are profiled._

We are interested in using mammalian cytological profiling data to provide phenotypic descriptions of the effect of natural products and natural product extracts on cell development, and to use these results in conjunction with high-resolution metabolomics analysis to relate chemical and biological features for the de novo prediction of natural product modes of action directly from primary screening data. The objective is to move the natural products discovery model from  the existing 'grind and find' paradigm, where little is known about structure or function until late in the discovery model, to an ordered hypothesis-driven discovery platform. 

## Image analysis and feature extraction
_Use image analysis software to extract features from images. This results in a data matrix where the rows correspond to cells in the experiment and the columns are the extracted image features._

We currently use a suite of 5 stains (nuclear, tubulin, actin, DNA synthesis, mitosis) and the commercial MetaXpress software from Molecular Devices for segmentation, feature extract and cell-by-cell quantifiction. 

## Image quality control
_Flag/remove images that are affected by technical artifacts or segmentation errors._

(How we do it)

## Data cleaning
_Filter out or impute missing values in the data matrix._

Missing or null values are usually the result of poor staining/ cell culture work. While the pipeline will run with null values, re-acquisition of primary imaging data is our primary solution to absent values in data matrix

## Normalize features
_Normalize cell features with respect to a reference distribution (e.g. by z-scoring against all DMSO cells on the plate)._

Export of raw per cell data is followed by 'his-diff' evaluation, which examines the distribution of feature values for the cell population vs. negative controls, and scores peak-to-peak differences in distribution maxima as either positive or negative values. Difference values are normalized to a -1 to +1 scale, and correlated using any of a number of standard correlation tools (e.g. Pearson).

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
