_italic_
**bold**
##Header
[[link|linking folder]]
##cBITE
Research in cBITE is dedicated to understanding and applying basic cell biological principles in the field of biomedical engineering. The research program is characterized by a holistic approach to both discovery and application, aiming at combining high throughput technologies, computational modeling and experimental cell biology to streamline the wealth of biological knowledge to real clinical applications. 
## Biological motivations
**Types of perturbations:** The TopoChip, a micro topography screening platform, enables the assessment of cell response to 2176 unique topographies in a single high-throughput screen. The topographical features were randomly selected from an in silico library of more than 150 million of topographies, which were designed from algorithm that synthesized patterns based on simple geometric elements –  circles, triangles and rectangles (Unadkat et al, 2011).
** Biological problems:** Topographical cues, have been repeatedly shown to dramatically influence cell behavior and phenotype. We perform high throughput screening to evaluate cellular response, cell morphology and the expression of phenotypic markers in response to topography. Systematically characterize the diversity of phenotypes, specifically, cell shape phenotypes that can be induced by topography .

<img src="https://raw.githubusercontent.com/wiki/shntnu/cytomining-hackathon-wiki/attachments/jmi12178-fig-0002.png" width="400">

 
## Image analysis and feature extraction
We use Matlab for images correction, for cell segmentation, for features extraction we are employing CellProfiler.
After acquisition of separate image of single topounits with size of 300 x 300 mcm, 4356 in total, all images are merged together with following  flat-field correction and image normalization (contrast stretching), After that we estimate background and subtract it. 
*. 1.2 Background removal. Background is estimated and subtracted using a procedure based on work in [Levesque MP et al, 2008]. The algorithm starts with an estimate of the background b equal to the measured signals. Next, a circular disk filter is applied on the background to generate a blurred version. In places where the measured signal is significantly higher than the blurred background (i.e. s > (blur(b) + 2<p)), the background estimate b is replaced by the blurred background estimate blur(b). This is repeated several times in order to converge. Value (p was tuned by hand. This procedure has as advantage that it, besides the average background, also removes the background variations. Figure shows the estimated background. Performing the background correction in the first phase of the pipeline allows us also to account for varying backgrounds between individual microscope images (Marc Hulsman, et. al., 2015).
 
a) Estimated background                                                         b) Background removed

## Image quality control
Focus quality Focus quality (a feature used for quality control) is calculated from the strength of the discontinuities in each image. Larger discontinuities indicate better (sharper) focus. A Laplace filter is used to quantify this, using the second order partial derivatives in an image. Large (absolute) values indicate better focus. The standard deviation measure is used to summarize these values per TopoUnit. (Marc Hulsman, et. al., 2015)

## Data cleaning
Quality metrics are calculated for each TopoUnit. These include focus quality and the (background) signal intensity of the different channels. Additionally, Cell Profiler determines the number of cells in each unit, and the extent to which objects are clumped together (artifacts are sometimes  misrecognized as clumps of nuclei by Cell Profiler). As technical artifacts often affect multipleneighboring TopoUnits together, we also determine for each quality metric the mean, minimum and maximum value observed in the directly neighboring TopoUnits. In total, this results in 64 quality metrics for each TopoUnit. Valid value ranges of these metrics are unfortunately influenced by experimental settings, such as seeding density and the used staining. Due to this, it is not possible to reliable detect outliers by putting default thresholds on these metrics. As alternative, we use a machine learning approach, which can automatically detect outliers. First, an initial guess is obtained on which units could be outliers, by applying M—estimation to several morphological factors (cell and nucleus extents and form factors). Subsequently, a linear logistic classifier is trained using this set of outliers, to separate them from non— outliers based on only the quality metrics. The classifier integrates the 64 quality measures into a posterior probability score. Next, the threshold for this score is determined, above which TopoUnits are considered outliers, by optimizing (all in cross validation) the Kruskal—Wallis statistic. The latter step helps to prevent the removal of real surface effects that were not captured by the regression model, as the Kruskal—Wallis test is not constrained to such a model. If a majority of the TopoUnits on a chip is considered outlier, we presume that the whole chip is affected, and automatically remove it (after which the outlier model is retrained). (Marc Hulsman, et. al., 2015) 
Alternative approach:
To find the most reproducable cell shape pattern acroass all replicas  we have used following set of outlier detection steps: 
*. For each topography, we see the distribution of cell counts across the repeats , then remove the replicates that have too few or too many cells, using 1.5 interquantile range rule
*. The next QC step is to remove bad segmentations, and this we do by finding cells that have too small or too large area or perimeter. Here the QC is done by considering the distribution of all cells within a given surface, that is, we consider all cells from all repeats and then do the filtering per cell. using 1.5 interquantile range rule 
*. The next QC step is to remove objects that are likely artifacts. We do this by looking at the distribution of cells shapes in a 5 dimensional shape space and then removing outliers using the mahalanobis-based outlier detection. These 5 shape features were selected from a total of 11 features by filtering based on correlation. Features that we too correlated were excluded. The mahalanobis-based outlier detection was then used to identify outliers in the 5-dimension space. The idea of this outlier detection is to compute the mahalanobis-based for each point from the center, then remove outliers based on that distance.
*. Final step was to consider all the repeats of a surface, then filter out repeats based on correlation of features between each other. 
Outlier detection is applied iterativly per surface (up to 20 replicas per surface ~400 cells) 

 


## Normalize features
Usually we do not normalize features. 
## Transform features 
If required by the analysis, we scale data. In some analysis, we used median and median absolute deviation for scaling.
## Correct for systematic effects
Part of the outlier detection step, described earlier.
## Select features / reduce dimensionality
_Select features that are most informative, based on some appropriate criterion, or, perform dimensionality reduction_
For unsupervised analysis we used PCA to reduce dimensionality, as well as filtering out features that highly correlated between each other and features that can be linearly predicted from others. 
For supervised analysis we used recursive feature elimination procedure. 
 

## Create per-well profiles 
_Aggregate single-cell data from each well to create a per-well morphological profile. This is typically done by computing the median across all cells in the well, per feature. Other approaches include methods to first identify sub-populations, then construct a profile by counting the number of cells in each sub-population._

We took the mean of medians, or trimmed means.

## Measure similarity between profiles
_An appropriate similarity metric is crucial to the downstream analysis. Pearson correlation and Euclidean distance are the most common metrics used._
Spearman correlation

## Downstream analysis / visualization
_Analysis/visualization performed after creating profiles. E.g. clustering, classification, visualization using 2D embeddings, etc._ 
Hierarchical clustering, boxplots, classification trees.
## References
* Unadkat H V. et al. “An Algorithm-Based Topographical Biomaterials Library to Instruct Cell Fate.” Proceedings of the National Academy of Sciences of the United States of America 108.40 (2011).
* Hulsman M et. al., Analysis of high-throughput screening reveals the effect of surface topographies on cellular morphology, Acta Biomaterialia, 15, (2015).
* Levesque MP, Lelievre M. Evaluation of the Iterative Method for Image Background Removal in Astronomical Images. 2008

