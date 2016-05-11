_**Instructions**: Here is an [[example|Workflow-Carpenter-lab]] of the morphological profiling data analysis workflow followed by the Carpenter lab. Please write down the workflow that you use in your own group, adding new steps if needed. Also, please provide references where relevant. During the hackathon, each group will be allotted 8 minutes to present their workflow._

## Biological motivations
_Biological problems addressed by your group that use morphological profiling and types of perturbations that are profiled._

From Huber Group website: 
Interests include _"High-throughput multidimensional phenotyping: mapping gene-gene and gene-drug interactions through computational image analysis of cell and tissue microscopy, machine learning and mathematical modelling."_
Types of perturbations used in previous experiments we have analyzed include 
- double knockdown RNAi
- drug screening on primary tumor samples
- screening of yeast gene deletion libraries

## Image analysis and feature extraction
_Use image analysis software to extract features from images. This results in a data matrix where the rows correspond to cells in the experiment and the columns are the extracted image features._

The Huber group uses and develops [EBImage](http://bioconductor.org/packages/EBImage/), an image processing and analysis toolbox for R. EBImage offers standard functionality, including image I/O, filtering, and segmentation. Useful aspects of its feature extraction algorithm are that it is easy to apply to layers (e.g. nuclei or tissue), and that it allows for computation of quantiles of image feature distributions rather than just mean or standard deviation; and more generally, that it seamlessly integrates with all the statistical functions of R (hypothesis tests, many different regression methods, machine learning such as clustering and classiciation, publication quality graphics, integration with other data types e.g. `omics). EBImage is distributed through [Bioconductor](http://www.bioconductor.org/), and is currently maintained by Andrzej Oles of the Huber Group.

<img src="https://raw.githubusercontent.com/wiki/shntnu/cytomining-hackathon-wiki/attachments/Huber-lab/EBImage.png" width="400">

Example EBImage cell and nuclei segmentation.

## Image quality control
_Flag/remove images that are affected by technical artifacts or segmentation errors._

Usually systematically bad imaging runs are caught by the experimenter and this information goes into the screen log file. Diagnostic plots and reports visualizing cell features at each level of analysis (image, well, batch) are made, and outlier detection can be rapidly made by assessing these plots. We automate that if/when needed. We organise the image data using the Bioconductor package [imageHTS](http://bioconductor.org/packages/imageHTS/), which also allows for cell label training and prediction to distinguish cells of interest from phenotypically uninteresting cells or problematic cells (e.g. over-exposed). Cell Profiler is also very popular at EMBL.

## Data cleaning
_Filter out or impute missing values in the data matrix._

Missing values are handled by setting them to NA, which is a built-in feature of the R language. NA values are correctly handled by base R functions and many R packages.

## Normalize features
_Normalize cell features with respect to a reference distribution (e.g. by z-scoring against all DMSO cells on the plate)._

Experimental design is first discussed before imaging to assess if the plate layout and controls are suitable. For simple plate layouts, normalizing to the plate median, or positive and negative controls, is usually sufficient. These standard normalization methods are available in the Bioconductor software cellHTS2 developed by the Huber lab. For more complex layouts, the group usually performs a customized normalization on the screen data table using packages such as Hadley Wickham's [dplyr](https://github.com/hadley/dplyr). We are preparing a manuscript outlining how to analyze more complex plate layouts.


## Transform features 
_Transform features as appropriate, e.g. log transform._

Usually a logarithmic transformation is preferred to give feature distributions a more symmetric shape, and make the data more suitable for downstream model fitting. Issues can arise when the image feature data approach zero or have negative values, since the logarithm has a singularity at zero. Instead, a generalized logarithmic transformation (glog) is often used. This behaves as the natural logarithm for high feature values, but has a shrinkage parameter ('c' below) to control noise for low feature values. The value of the shrinkage parameter can be chosen empirically e.g. set to a quantile of the feature distribution, or more systematically using packages such as [vsn](http://bioconductor.org/packages/vsn/).

    glog <- function(x, c) log(0.5 * (x + sqrt(x^2 + c^2)))

<img src="https://raw.githubusercontent.com/wiki/shntnu/cytomining-hackathon-wiki/attachments/Huber-lab/glogExample.png" width="600">

Left, an asymmetric feature distribution with some negative values. Right, the same distribution transformed by a glog, with 'c' set to the 5% quantile of the feature distribution.

## Correct for systematic effects
_Systematic noise such as plate effects need to handled._

Spatial biases in signal on plates are visualized using plate and screen plots. These can be corrected using spatial smoothing. In the [cellHTS2](https://www.bioconductor.org/packages/cellHTS2/) package the normalization method "locfit" fits a 2d surface to each plate, and "Bscore" corrects for row and column biases using a two-way median polish. For experiments where spatial bias is likely to be a problem on plate edges, we recommend placing important controls away from the edges. Where possible, metadata is pulled from the microscope or plate reader file to assess how technical covariates affect imaging signal. Plots of feature values over time are also useful to identify drift.


## Select features / reduce dimensionality
_Select features that are most informative, based on some appropriate criterion, or, perform dimensionality reduction_

Feature correlation across technical replicates is used to remove features that have high technical variation. If biological replicates are present, the iterative fitting method of Fischer et al. may be used to identify the most informative and orthogonal features from the remaining feature set (see the function "applyDimensionReduction" in the [DmelSGI](https://www.bioconductor.org/packages/DmelSGI/) Bioconductor package). The procedure is inspired by PCA, but has a number of advantages. First, original features are returned by the algorithm, as opposed to linear combinations of them. Second, the method starts by fitting a series of simple models (pairs of features) and iteratively fits more complex models until all informative features have been chosen. By contrast, PCA fits all features all at once, and so can be more susceptible to technical problems with the fitting procedure. If no biological replicates are present, PCA is still a good choice for reducing the dimensionality.

## Create per-well profiles 
_Aggregate single-cell data from each well to create a per-well morphological profile. This is typically done by computing the median across all cells in the well, per feature. Other approaches include methods to first identify sub-populations, then construct a profile by counting the number of cells in each sub-population._

There is no single approach that we take. It depends on the experiment and what kind of signal the experiment is looking for. For most purposes, summarizing by the median is a sensible choice.

## Measure similarity between profiles
_An appropriate similarity metric is crucial to the downstream analysis. Pearson correlation and Euclidean distance are the most common metrics used._

Correlation is used to measure profile similarity. For genetic interaction screens, profiles can additionally be used to assess the direction of interactions. Fisher et al. first calculate the "phi" vector that capturing the difference between the observed phenotype and the expected phenotype (sum of the profile vectors from the individual knockdowns) in the N-dimensional phenotypic space. If the phi vector is parallel or anti-parallel to one of the individual knockdown vectors, this can indicate an aggravating or alleviating interaction.

<img src="https://raw.githubusercontent.com/wiki/shntnu/cytomining-hackathon-wiki/attachments/Huber-lab/interactionExample.png" width="400">

Taken from Fischer et al. (2015).

## Downstream analysis / visualization
_Analysis/visualization performed after creating profiles. E.g. clustering, classification, visualization using 2D embeddings, etc._ 

The type of downstream analysis is highly dependent on the biological question asked by the experiment and the interests of our biologist or clinical colleagues. Tools commonly used by the lab are R-shiny, [ggplot2](https://github.com/hadley/ggplot2) (for visualization), clustering, linear model fitting, gene set enrichment analysis, and PCA. knitr/sweave reproducible research documents are used to keep track of the downstream analysis and eventual production of paper figures.

---

## References
* Florian Fuchs, Gregoire Pau, Dominique Kranz, Oleg Skylar, Christoph Budjan, Sandra Steinbrink, Thomas Horn, Algelika Pedal, Wolfgang Huber, and Michael Boutros, "Clustering phenotype populations by genome-wide RNAi and multiparametric imaging", Molecular Systems Biology, 6(370), 2010.
* Wolfgang Huber, Anja von Heydebreck, Holger Sueltmann, Annemarie Poustka, and Martin Vingron, "Parameter estimation for the calibration and variance stabilization of microarray data", Statistical Applications in Genetics and Molecular Biology, 2(1), 2003.
* Bernd Fischer, Thomas Sandmann, Thomas Horn, Maximilian Billmann, Varun Chaudhary, Wolfgang Huber, and Michael Boutros, "A map of directional genetic interactions in a metazoan cell", eLife, 4, 2015.
* Christina Laufer, Bernd Fischer, Maximilian Billmann, Wolfgang Huber, and Michael Boutros, "Mapping genetic interactions in human cancer cells with RNAi and multiparametric phenotyping", Nature Methods, 10(5), 2013.
* Marco Breinig, Felix A. Klein, Wolfgang Huber, and Michael Boutros, "A chemical-genetic interaction map of small molecules using high-throughput imaging in cancer cells", Molecular Systems Biology, 11(12), 2015.
