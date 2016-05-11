_**Instructions**: Here is an [[example|Workflow-Carpenter-lab]] of the morphological profiling data analysis workflow followed by the Carpenter lab. Please write down the workflow that you use in your own group, adding new steps if needed. Also, please provide references where relevant. During the hackathon, each group will be allotted 8 minutes to present their workflow._

## Biological motivations
_Biological problems addressed by your group that use morphological profiling and types of perturbations that are profiled._

1. Analysis of the uptake of (fluorescent) nanoparticles by cells
2. The determination of cell cycle control mechanism in fission yeast
3. Identification of cell phenotypes using ImageStream data with as few cell markers as possible
4. Development of a micro nuclear assay using the ImageStream for genotoxic assessment of compounds

# A TYPICAL PIPELINE FOR IDENTIFICATION OF CELL CYCLE  

# Image acquisition by imaging flow cytometry. 
Typically use the ImageStream X platform to capture images of asynchronously growing Jurkat cells. For each cell, we captured images of brightfield and darkfield as well as fluorescent channels to measure the Propidium Iodide (PI) that quantifies DNA content and an anti-phospho-histone (pH3) antibody to identify cells in mitosis. 

## Image quality control
After image acquisition, we used the IDEAS analysis tool (this is software that accompanies the ImageStream X software) to discard multiple cells or debris, omitting them from further analysis.

We usually use a RMS gradient metric to discard out of focus cells

Followed by a perimeter/area metric to discard cells which are 'clumped'

## Image pre-processing. 
The image sizes from the ImageStream cytometer range between ~30x30 and 60x60 pixels (We reshape their sizes to 55x55 pixel images by either adding pixels with random values that we sampled from the background of the image for images, which are smaller or by discarding pixels on the edge of the image for images, which are too large. We then tile the images to 15x15 montages, with up to 225 cells per montage. 


## Segmentation and feature extraction. 
We load the image montages of 15x15 cells into the open source image software CellProfiler (version 2.1.1). The darkfield image shows light scattered from the cells within a cone centered at a 90° angle and hence does not necessarily depict the cell’s physical shape nor does it align with the brightfield image. Therefore we do not segment the darkfield image but instead use the full image for further analysis. In the brightfield image, there is sufficient contrast between the cells and the flow media to robustly segment the cells. We segment the cells in the brightfield image by enhancing the edges of the cells and thresholding on the pixel values. We then extract features, which we categorized into area and shape, Zernike polynomials, granularity, intensity, radial distribution, and texture. The CellProfiler pipeline to carry out all of these steps is provided (The measurements are exported in a text file, an example of which is provided The measurements are post-processed using a Matlab script to discard cells with missing values.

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