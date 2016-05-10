_**Instructions**: Here is an [[example|Workflow-Carpenter-lab]] of the morphological profiling data analysis workflow followed by the Carpenter lab. Please write down the workflow that you use in your own group, adding new steps if needed. Also, please provide references where relevant. During the hackathon, each group will be allotted 8 minutes to present their workflow._

## Biological motivations
_Biological problems addressed by your group that use morphological profiling and types of perturbations that are profiled._

Focusing on profiling of small molecules to predict target(s)/mechanism-of-action, identifying off-target/toxicity effects, identifying compounds with similar phenotypic effect but different chemical structure (scaffold-hoping), enriching hit sets from HTS campaigns and characterizing compound library composition (how different is this library to what we already have?).

Types of perturbations: Small molecules, some projects +/- infectious pathogens; to muss lesser extend RNAi; CRISPR experiments planned. Mostly in human cell lines, some experiments in primary patient cells.

## Image analysis and feature extraction
_Use image analysis software to extract features from images. This results in a data matrix where the rows correspond to cells in the experiment and the columns are the extracted image features._

Acapella/Columbus (PerkinElmer) and CellProfiler.

## Image quality control
_Flag/remove images that are affected by technical artifacts or segmentation errors._

We upload all data (well-level data, single-cell data and montages of raw images and segmentation outlines) to "Phaedra", an open-source high-content imaging analysis tool.

![](https://github.com/SteffenJaensch/hello-world/blob/master/phaedra.png)
http://www.phaedra.io/

In Phaedra, heat maps, scatter plots and image views are linked with each other and help to efficiently identify and reject wells with technical artifacts by manual inspection. Wells can be sorted across plates by (QC-)features to narrow down the set of wells that are likely to have artifacts. Training sets for supervised machine learning can be assembled interactively by placing wells or single cells in 'silos' and Knime workflows can be executed directly in Phaedra.  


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
