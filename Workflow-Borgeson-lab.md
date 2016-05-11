
## Biological motivations
_Biological problems addressed by your group that use morphological profiling and types of perturbations that are profiled._

At Recursion, we are primarily interested in finding treatments to rare genetic diseases. We aim to do this by finding repurposable drugs through image based high throughput screening. We use siRNA (and hopefully soon, CRISPR) to knockdown genes, identify those with strong phenotypes, and then screen those strong phenotypes with drug libraries (either internal or partner provided).

## Image analysis and feature extraction
_Use image analysis software to extract features from images. This results in a data matrix where the rows correspond to cells in the experiment and the columns are the extracted image features._

We use CellProfiler on 5-channel images to segment our cells and extract ~700 features.

## Image quality control
_Flag/remove images that are affected by technical artifacts or segmentation errors._

We use an in-house image viewer tool to check for technical artifacts across an entire experiment (3 - 28, 384-well plates) at a time.

## Data cleaning
_Filter out or impute missing values in the data matrix._

Remove wells with known problems identified either in the previous step or elsewhere (clogged tips, missing siRNA, etc.).

## Normalize features and correct for systematic effects
_Normalize cell features with respect to a reference distribution (e.g. by z-scoring against all DMSO cells on the plate)._

We fit a ridge regression model, $R(X) \approx Y$, to model systematic plate and experimental effects. Here, $X$ is a by-group, one-hot encoded matrix containing information on an experiment, plate, row and column, and $Y$ are the CP (or downstream) features. We use $Y - R(X)$ as our detrended, normalized features. This handles any systematic plate effects and experimental effect simultaneously.

## Select features / reduce dimensionality
_Select features that are most informative, based on some appropriate criterion, or, perform dimensionality reduction_

We use PCA to reduce the dimensionality, preserving 99.9% of the variance. This results in approximately a 4x decrease in dimensionality.

## Downstream analysis / visualization
_Analysis/visualization performed after creating profiles. E.g. clustering, classification, visualization using 2D embeddings, etc._ 

We use interactive IPython notebooks to visualize and convey our results.