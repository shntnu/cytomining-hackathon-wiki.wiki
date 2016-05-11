## Biological motivations
The biological motivation for morphological profiling in Horvath group at the Institute for Molecular Medicine Finland (FIMM), University of Helsinki, and at the Hungarian Academy of Sciences is to screen drugs for patient-derived cells and find the most suitable drug or a combination of drugs for individual patient. The collection including over 500 approved and on-trial drugs have been tested for multiple different types of cancers for patient-derived cells and cell lines.

## Image analysis and feature extraction
Non-uniform illumination is corrected using CIDRE method ([Smith et al, 2015](https://dx.doi.org/10.1038/nmeth.3323)) as a preprocessing step for image analysis. CIDRE creates illumination model for each channel using all recorded images of the channel in a plate, and uses the model with energy minimization to correct illumination (Fig. 1).

![](https://raw.githubusercontent.com/wiki/shntnu/cytomining-hackathon-wiki/attachments/Horvath_cidre.png)
Figure 1. Left raw image, right corrected image. Intensities have been scaled for better visual appearance.

Mostly CellProfiler and some algorithms in Matlab are used to segment nuclei and cell cytoplasm or regions surrounding the nuclei. From the segmented regions we measure various intensity, shape and texture features for our phenotype studies as well as for studies related to individual cells.

## Image analysis quality control
* We visualize the number of segmented cells in every well of all plates to identify possibly falsely segmented wells. Often this can be seen as too many objects.
* In case segmentation was unable to detect cells at all or missed many cells due to bad focus level in imaging, we are visually able to see this when we study the effects of a drug in increasing concentrations. The effect should be systematic. We also automatically detect these strong local minima and maxima which are visually checked.

## Phenotypic classification

We use Advanced Cell Classifier (http://www.cellclassifier.org) ([Horvath et al., 2011](https://dx.doi.org/10.1177/1087057111414878)) for annotation of a training set of cells and then to classify all segmented cells of the experiment. Advanced Cell Classifier is software for supervised machine learning with approximately 20 classifiers and many tools to aid teaching of the model and to find new phenotypes.

## Normalize features
_Normalize cell features with respect to a reference distribution (e.g. by z-scoring against all DMSO cells on the plate)._

(How we do it)

## Correct for systematic effects
Based on our earlier experiments with non imaging-based assays we leave the first (1.) and the last (24.) column empty in our current 384 well plate set design.

(How we do it)

## Select features / reduce dimensionality
_Select features that are most informative, based on some appropriate criterion, or, perform dimensionality reduction_

- In case of smaller experiments we do not apply feature reduction (~200-500 features). For bigger dataset we use PCA or weka's InfoGain package.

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
* Horvath, P., Wild, T., Kutay, U., Csucs, G. (2011). Machine learning improves the precision and robustness of high-content screens, using non-linear multi-parametric methods to analyze screening results. Journal of Biomolecular Screening, 16(9), 1059-1067.[https://dx.doi.org/10.1177/1087057111414878 ](https://dx.doi.org/10.1177/1087057111414878)
* Smith, K., Li, Y., Piccinini, F., Csucs, G., Balazs, C., Bevilacqua, A., & Horvath, P. (2015). CIDRE: an illumination-correction method for optical microscopy. Nature methods, 12(5), 404-406. [https://dx.doi.org/10.1038/nmeth.3323](https://dx.doi.org/10.1038/nmeth.3323)
* ...
