# Spatial Transcriptomics of a Breast Tumor: Cluster Consistency Across Adjacent Sections

**Author:** Dua Zahid, BS Biotechnology, International Islamic University Islamabad

## Question
Do unsupervised expression clusters of a Visium breast tumor section reproduce in an adjacent section, and are the clusters spatially coherent?

## Data (public)
- 10x Genomics Visium human breast cancer (invasive ductal carcinoma, fresh frozen), Block A, Sections 1 and 2, loaded through squidpy's example data (exampledata.scverse.org). Both sections come from the same tissue block and the same donor.
- Section 1: 3,798 spots (3,606 after filtering). Section 2: 3,987 spots (3,929 after filtering).

## Method
- Filters: at least 3,000 UMI per spot, mitochondrial fraction below 20%, genes detected in at least 10 spots.
- Normalize to 10,000 counts, log1p, 3,000 highly variable genes, PCA (30 components), kNN graph (15 neighbors), Leiden clustering (resolution 0.5). Same settings for both sections; fixed random seed.
- Clusters were found independently in each section (9 in Section 1, 12 in Section 2).
- Cross-section matching: Pearson correlation between cluster mean expression profiles on 4,184 shared genes (each gene centered across clusters within its section).
- Spatial coherence: squidpy neighborhood enrichment (1,000 permutations) on a 6-neighbor grid graph.

## Results
- 8 of 9 Section 1 clusters have a mutual best match in Section 2 (r = 0.86 to 0.98).
- 11 of 12 Section 2 clusters correlate above 0.8 with at least one Section 1 cluster. The exception (S2-2) is dominated by mitochondrial genes and may be technical.
- Section 2 splits some Section 1 regions into finer clusters (for example S1-6 corresponds to both S2-6 and S2-8; S1-0 and S1-2 both map to S2-1).
- Every cluster is strongly enriched next to itself (z-score median 88.4 in Section 1 and 89.1 in Section 2), and all cross-cluster pairs are depleted relative to random (maximum z of -4.2 and -2.0). This shows the clusters are spatially coherent domains.
- Direct contact counts: about 84% of spot-to-spot contacts lie within the same cluster (0.838 in Section 1, 0.848 in Section 2). In each section one cluster (labelled 2 in both, by coincidence of numbering) is among the top two neighbors of most other clusters. These are not the same cluster: S1-2 is stroma/immune-rich (COL6A2, C3, C1QA among its markers), while S2-2 is dominated by mitochondrial genes and does not match any Section 1 cluster (r < 0.5). Whether the two occupy the same tissue region for different biological or technical reasons was not resolved.

## Limitations
- The two sections are neighbors from one donor, so agreement shows pipeline consistency, not generalization across patients.
- Visium spots contain several cells; clusters are tissue neighborhoods, not cell types. I did not assign cell types.
- Cluster resolution and filters were not tuned; some differences in cluster number may reflect resolution.
- The neighborhood enrichment z-score does not show which different clusters border each other; border contacts were counted directly instead (see Results). No cell-type labels were assigned, so the border structure describes expression-defined regions only.
- Data are from squidpy's hosted copy, and its summary numbers differ slightly from the 10x web page, so I did not verify they are the same processing version.

## Reproduce
`analysis_notebook.ipynb` is my working log in Google Colab (install scanpy, squidpy, igraph, then run cells in order).

## Figures
See `results/`.
