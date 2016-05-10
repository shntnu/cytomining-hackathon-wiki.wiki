## Biological motivations

The Connectivity Map (CMap, Subramanian Lab) is a collection of genome-wide transcriptional expression profiles from cultured human cells treated with various perturbagens and pattern-matching algorithms that together enable the discovery of functional connections between drugs, genes and diseases through the transitory feature of common gene-expression changes.

Types of perturbations: Compounds, knockdown using RNAi reagents, knockout with CRISPR, overexpression using ORF constructs


## Workflow

CMap uses the L1000 assay to measure a reduced representation of the transcriptome. L1000 is a bead-based, high-throughput gene expression assay in which cultured cells are treated with various chemical and genetic perturbations and the corresponding transcriptional responses are measured. The data are processed through a computational pipeline that converts raw flourescence intensity into differential gene expression sigantures. We take advantage of the high degree of inter-gene correlations to reduce the number of gene measurements needed to generate meaningful perturbational signatures from ~20,000 genes to ~1,000 genes (precisely 978 genes).

![CMap_workflow](http://www.lincscloud.org/l1000/images/L1000_data_flow.png)

* Level 1 - (LXB) Raw, unprocessed flow cytometry data from Luminex scanners. One LXB file is generated for each well of a 384-well plate, and each file contains a fluorescence intensity value for every observed analyte in the well

* Level 2 - (GEX) Gene expression values per 978 genes after de-convolution from Luminex beads

* Level 3 - (QNORM + INF) Gene expression profiles of both directly measured landmark transcripts plus imputed genes. Normalized using invariant set scaling followed by quantile normalization

* Level 4 - (ZSPC) Differential expression computed by robust z-scores for each profile relative to population control

* Level 5 - (SIG) Level 4 replicates are aggregated into signatures


## Select features / reduce dimensionality
All features (978 genes) are used and weighted equally. Inferred genes are generally not used unless it is necessary to combine L1000 data with external data sets

## Measure similarity between profiles
Spearman correlation and the weighted Kolmogorov-Smirnov statistic (see GSEA reference) are the most common similarity measures between signatures.


## References
* [CMap](http://science.sciencemag.org/content/313/5795/1929.full?ijkey=ylc.v/5sDLGKI&keytype=ref&siteid=sci)
* [GSEA](http://www.pnas.org/content/102/43/15545.full)