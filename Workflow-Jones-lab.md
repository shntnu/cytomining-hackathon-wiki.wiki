_**Instructions**: Here is an [[example|Workflow-Carpenter-lab]] of the morphological profiling data analysis workflow followed by the Carpenter lab. Please write down the workflow that you use in your own group, adding new steps if needed. Also, please provide references where relevant. During the hackathon, each group will be allotted 8 minutes to present their workflow._

## Biological motivations

We are attempting to reconstruct the physical structure, connectivity, and activity of neurons at the nanoscale in a cubic millimeter of neural tissue.

## Image analysis and feature extraction

Physical activity is recorded using two-photon microscopy in animals performing a learned visual task.  We sacrifice these animals and extract a portion of the cortex imaged in 2photon, embed in epon resin, image with X-ray tomography at 20-50nm resolution, then use a microtome and scanning electron microscope to image at 30nm (slice) x 4nm x 4nm.  At that resolution, 1 mm^3 == 2 Petavoxels of imaging data (33K slices by 250Kx250K pixels).

These three modalities will be co-registered.  The EM images will be used to extract structure and connectivity (synapse) data of the sample, using convolutional neural networks to solve the segmentation problem via pixel affinities & thresholding.

## Image quality control

Most failures are due to physical loss or damage of the sample during cutting, or poor focus on the sample during imaging.  The latter we can solve by reimaging, but our methods have to be robust to missing slices and physical artifacts (folding, tearing) in the physical sample.  The X-ray data will provide a backup path to good co-registration of slices.

## Data cleaning

We postprocess segmentations from the CNN to produce better segmentations.  Biologists proofread the final segmentation, usually for a subset of neurons that they will then do further analysis on.

## Normalize features, Transform features, Correct for systematic effects

Not really applicable to our work.

## Select features / reduce dimensionality

We can reduce the final result to a connectivity/interaction graph that is much smaller than the original imaging data.  This is the primary data of interest to the biologists.

---

## References
* [Our approach (somewhat out of date)](http://arxiv.org/abs/1303.7186)
* [Learning pixel affinities](http://papers.nips.cc/paper/3887-maximin-affinity-learning-of-image-segmentation)
* [Biological analysis of a much smaller subvolume of cortex](http://www.cell.com/cell/abstract/S0092-8674(15)00824-7?_returnURL=http%3A%2F%2Flinkinghub.elsevier.com%2Fretrieve%2Fpii%2FS0092867415008247%3Fshowall%3Dtrue)
* [Another analysis, from the visual cortex](http://www.sciencedirect.com.ezp-prod1.hul.harvard.edu/science/article/pii/S0092867416301350)
