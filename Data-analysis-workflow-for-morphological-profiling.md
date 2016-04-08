Welcome participants of the [Cytomining hackathon](http://hack.cytominr.org/)! 

Here is an outline of a typical data analysis workflow for morphological profiling; this will provide a structure for the event.

Please contribute! 
- For each step, write down how you do it in your own work.
- Provide references where relevant 
- Add new steps 

## Image analysis and feature extraction
Use image analysis software to extract features from images. This results in a data matrix where the rows correspond to cells in the experiment and the columns are the extracted image features.

Examples:
* In [(Gustafsdottir 2013)](http://dx.doi.org/10.1371/journal.pone.0080999), [(Wawer 2014)](http://dx.doi.org/10.1073/pnas.1410933111), and [(Singh 2015)](http://dx.doi.org/10.1371/journal.pone.0131370), CellProfiler is used to extract features.
* In [(Fischer 2015)](http://dx.doi.org/10.7554/eLife.05464#sthash.YCyZVYX4.dpuf), EBImage is used to extract features.
* In Carpenter lab publications, the illumination correction approach described in [(Singh 2014)](http://dx.doi.org/10.1371/journal.pone.0131370) is used to correct intensity values across each field of view to handle uneven illumination. 

## Image quality control
Flag/remove images that are affected by technical artifacts or segmentation errors. 

Examples:
* In Carpenter lab publications, the workflow described in ([Bray 2012](http://dx.doi.org/10.1177/1087057111420292) and [Bray 2016 (in revision)](https://raw.githubusercontent.com/wiki/shntnu/cytomining-hackathon-wiki/attachments/Bray_M_MiMB_Using_CP_for_QC_Revision1.pdf) is used to remove images affected by out-of-focus and debris/saturation issues, using CellProfiler and CellProfiler Analyst.

## Data cleaning
Filter out or impute missing values in the data matrix. 

Examples:
* In [(Singh 2015)](http://dx.doi.org/10.1371/journal.pone.0131370), rows containing a missing value were removed from the data matrix

## Normalize features
Normalize cell features with respect to a reference distribution (e.g. by z-scoring against all DMSO cells on the plate)

Examples:
* In [(Singh 2015)](http://dx.doi.org/10.1371/journal.pone.0131370): "For each feature, the median and median absolute deviation were calculated across all untreated cells within a plate; feature values for all the cells in the plate were then normalized by subtracting the median and dividing by the median absolute deviation (MAD) times 1.4826. Features having MAD = 0 in any plate were excluded."

## Transform features 
Transform features so that their distributions are standard - e.g. Gaussian

Examples:
* In [(Fischer 2015)](http://dx.doi.org/10.7554/eLife.05464#sthash.YCyZVYX4.dpuf): "All feature data were subjected to a variance-stabilising transformation [(Huber et al., 2002)](http://dx.doi.org/10.1093/bioinformatics/18.suppl_1.S96) that interpolates between the logarithm function for large values and a linear function around 0. The transformation reduced heteroskedasticity and improved the fit of the multiplicative model, which was verified by the concentration of residuals around 0."

## Correct for systematic effects
Systematic noise such as plate effects need to handled. 
First test if such an effect exists, then correct for it using methods such as median polish

## Select features
Select features that are most informative, based on some appropriate criterion
For instance, filter features based on their reproducibility across replicates.

Examples:
* In [(Fischer 2015)](http://dx.doi.org/10.7554/eLife.05464#sthash.YCyZVYX4.dpuf): "We then aimed at selecting an informative, non-redundant subset of these features for further analysis by an automated procedure. First, we eliminated those features that were not sufficiently reproducible between replicates (cor <0.6) (Figure 1C). We then started the feature selection with three manually chosen features based on their interpretability and to facilitate comparability with previous work: number of cells, fraction of mitotic cells and cell area [(Horn et al., 2011)](http://dx.doi.org/10.1038/nmeth.1581). Subsequently, for each further feature, we fit a linear regression that modelled the feature's values over all experiments as a function of the already selected features. The residuals of this fit were used to measure new information content not yet covered by the already selected features (Figure 1D). Among candidate features, we selected the one with the maximum correlation coefficient of residuals between two replicates. This procedure was iterated, and in each iteration we computed the fraction of features with positive correlation coefficients. The iteration was stopped when this fraction no longer exceeded 0.5 (Figure 1D). This choice of cut-off was motivated by the fact that for a set of uninformative features, the fraction is expected to be 0.5."

## Create per-well profiles 
Aggregate single-cell data from each well to create a per-well morphological profile. This is typically done by computing the median across all cells in the well, per feature.
Other approaches include methods to first identify sub-populations, then construct a profile by counting the number of cells in each sub-population

Examples:
* In [(Singh 2015)](http://dx.doi.org/10.1371/journal.pone.0131370), for each of the wells, the median for each feature was computed across the cells in the well.
* In [(Fischer 2015)](http://dx.doi.org/10.7554/eLife.05464#sthash.YCyZVYX4.dpuf): "To obtain features per experiment (cell population), averages of per-cell features were computed separately for mitotic and non-mitotic cells."

## Measure similarity between profiles
An appropriate similarity metric is crucial to the downstream analysis. Pearson correlation and Euclidean distance are the most common metrics used

Examples:
* In [(Singh 2015)](http://dx.doi.org/10.1371/journal.pone.0131370), Spearman correlation was used to measure similarity between profiles
* In [(Fischer 2015)](http://dx.doi.org/10.7554/eLife.05464#sthash.YCyZVYX4.dpuf), Pearson correlation was used to measure similarity between profiles

---

## References
* Singh, S. et al. [Morphological Profiles of RNAi-Induced Gene Knockdown Are Highly Reproducible but Dominated by Seed Effects.](http://dx.doi.org/10.1371/journal.pone.0131370) PLoS One 10, e0131370 (2015).
* Wawer, M. J. et al. [Toward performance-diverse small-molecule libraries for cell-based phenotypic screening using multiplexed high-dimensional profiling.](http://dx.doi.org/10.1073/pnas.1410933111) Proc. Natl. Acad. Sci. U. S. A. 111, 10911–10916 (2014).
* Gustafsdottir, S. M. et al. [Multiplex cytological profiling assay to measure diverse cellular states.](http://dx.doi.org/10.1371/journal.pone.0080999) PLoS One 8, e80999 (2013).
* Fischer, B. et al. [A map of directional genetic interactions in a metazoan cell.](http://dx.doi.org/10.7554/eLife.05464#sthash.YCyZVYX4.dpuf). Elife 4, (2015).
* Huber, W., von Heydebreck, A., Sültmann, H., Poustka, A. & Vingron, M. [Variance stabilization applied to microarray data calibration and to the quantification of differential expression](http://dx.doi.org/10.1093/bioinformatics/18.suppl_1.S96). Bioinformatics 18, S96–S104 (2002).
* Bray, M-A, Fraser A.N., Hasaka T.P. & Carpenter A.E. [Workflow and metrics for image quality control in large-scale high-content screens](http://dx.doi.org/10.1177/1087057111420292). J. Biomol. Screen. 17(2):135-143 (2012).