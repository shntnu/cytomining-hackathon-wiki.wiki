## Biological motivations

We are interested in identifying and classifying mechanism of action of known and unknown compounds, target deconvolution coupling high-content imaging with proteomics. Screening known and unknown compounds against complex disease models to better predict *in vivo* efficacy.


## Image analysis and feature extraction

We use a mixture of CellProfiler and MetaXpress (Molecular Devices) to segment and extract measurements from cells. The choice of software depends on the lab member, the number of images and the complexity of the assay.

## Image quality control

To detect debris and out-of-focus images, we find outliers in the ImageQuality measurements produced by CellProfiler.

- PowerLogLogSlope [\[1\]](http://jbx.sagepub.com/content/17/2/266) (DAPI/Hoechst channel), remove images > 3rd quartile + 1.5 * IQR.
- Hampel outlier test on all ImageQuality metrics. Remove images that are outliers in a large proportion of metrics.
- Remove images with none of very few cells.

## Data cleaning

1. Identify columns that contain all `NA` values.
2. Remove rows containing any `NA` values, subsetting the data by `complete.cases()`. 

## Normalize features

This varies depending on the assay. A typical approach would be to take the median value of the negative control per plate, per feature: and subtract this value from the treated wells. Another approach is to divide by the negative control median, this centres the values on the negative control although skews the data toward positive values.

## Transform features 

We use a robust z-score to scale and center the values per feature.

## Correct for systematic effects

We visualise plate maps as a heatmap by cell count and first principal component to detect systematic effects. Plates are removed if systematic effects are observed. Unfortunately we use plate layouts that prevent the use of a median polish.

## Select features / reduce dimensionality

1. Features are selected by removing pairs of highly correlated features - `caret::findCorrelation()`)

2. Features are removed that have little to no variance - `caret::nearZeroVar()`

3. Features are removed if they have poor correlation between negative and positive control replicates

- If there is an informative positive control, then we use a random forest to classify positive and negatice controls, and then select features based on those that most decrease classification accuracy if they were removed.

- PCA, using number of principal components that capture x proportion of the variance.

## Create per-well profiles 

We aggregate each feature by the median for that well.

## Measure similarity between profiles

Typically Manhattan distance (l1 norm) or Spearman correlation between profiles.

## Downstream analysis / visualization
_Analysis/visualization performed after creating profiles. E.g. clustering, classification, visualization using 2D embeddings, etc._ 

---

## References
* [1] Bray, M-A, Fraser A.N., Hasaka T.P. & Carpenter A.E. [Workflow and metrics for image quality control in large-scale high-content screens](http://jbx.sagepub.com/content/17/2/266). J. Biomol. Screen. 17(2):135-143 (2012).
