# bacterial_alcohol_oxidases
# Sequence and structural comparisons of bacterial alcohol oxidases

Code related to Dickey et al. Revised and resubmitted to ACS Catalysis on 27 Dec 2026.

We screened 52 proteins for soluble expression and activity on vanillyl alcohol in *E. coli*. We selected four of these proteins (BuAO, RbAO, MaAO and CoAO) for further characterization. Here we compare them with enzymes of known structure and with the other highly expressed proteins in the same sequence cluster.

## Running the notebook

1. Open `AO_analysis.ipynb` in Google Colab using a CPU runtime. Have `AO_inputs.zip` available and leave it zipped.
2. To repeat the Foldseek search, first place `PDB100_250101_search.zip` in the runtime's working directory (usually `/content`). To start with our original search results, skip this step.
3. Choose **Runtime → Run all** and select `AO_inputs.zip` when prompted. The first cell reports which search data will be used. The last cell runs the analysis and downloads `AO_results.xlsx`.

In local Jupyter, place the archives in the working directory before running the notebook. The notebook uses a temporary directory and an isolated Python 3.12 environment so that the installed version of Python in Colab can differ from the one used for TM-align. The cells headed by `%%writefile` assemble the analysis in order. If you edit a cell, run the notebook from the top.

## Inputs

The smaller archive contains the following files.

| File or directory | Contents |
| --- | --- |
| `models/` | The 52 AlphaFold models used in our screen |
| `screen.csv` | Protein names, accessions, cluster assignments, relative soluble band intensities (%) and residues at the 16 selected positions, numbered according to VjAO |
| `aligned.faa` | Our MAFFT alignment of the 44 GMC-like proteins and 13 references |
| `refs/` | Five structures as deposited in the [Protein Data Bank](https://www.rcsb.org/), including the flavin coordinates |
| `foldseek.tsv` and `broad/` | The original Foldseek hits and Cα coordinates of the 122 chains used for TM-align |
| `dali.csv` | Six positions in AcCO6 (9UGM-A) from the DALI alignment with BuAO |

We retained the cluster assignments and the 16 columns selected after inspection of the original alignment. We use Lys at VjAO position 201 when counting differences, since Lys and Ala each occurred in 11 of the 26 highly expressed members of the cluster. Gaps count as differences. We use the complete models for structural comparisons and the translated sequences for sequence identity calculations.

## Repeating the PDB100 search

We used [Foldseek](https://github.com/steineggerlab/foldseek/tree/da3e12287c662f91caa07313f83f6731b7ced430) with PDB100 release 250101. With the database archive present, the notebook checks for that revision of Foldseek and builds it from source if needed. The build requires internet access and a Linux x86-64 CPU with AVX2, a C++ compiler, make, curl and tar. The notebook obtains CMake and, if needed, a local Rust toolchain. Building Foldseek can take several minutes.

We ranked chains by bit score before applying coverage and E-value criteria. EsAO and AsAO each gave the same top score with two EUGO chains. We report the first of the two alphabetically. For each of the four profiled proteins, 122 chains from 108 PDB entries met the thresholds of at least 80% coverage of both proteins and an E-value of at most 10⁻¹⁵.

The notebook checks the fresh search against the saved query–target pairs, ranks, bit scores, E-values, coverage values and exported coordinates. Both routes run all 488 TM-align comparisons and calculate the mean of the two length-normalized TM-scores.

## Reading the workbook

The first three worksheets contain residue frequencies and properties, expression measurements for the 30 members of the cluster and global Cα RMSDs. The scatter plot separates coincident points horizontally. Use **Differences** for the integer count and **Plot x** to reproduce the offsets.

The remaining worksheets give the residue counts and solvent accessibilities, Foldseek rankings, structural comparisons, sequence identities, active-site alignments, comparisons near flavin N5 and comparisons among the 26 highly expressed proteins. Counts, percentages, scores and RMSDs are numeric, so they can be used directly in Excel or Origin.

For the five detailed comparisons we use chain A of ShAAO (8RPG), SdAAO (8RPF), oxidized and reduced *Methylovorus* HMFO (4UDP and 4UDQ) and fatty acid photodecarboxylase (6ZH7). The global RMSDs use a least-squares fit of corresponding Cα atoms. For the comparisons near N5, we measure displacement after the global TM-align superposition and then fit the selected atoms locally. We retain the coordinate precision of the original superposed PDB files for the local fits.

For sequence identity we use the native ShAAO and SdAAO sequences (WP_190019735.1 and WP_138089821.1), *Methylovorus* HMFO (4UDP) and the two *Pseudomonas* HMFOs (WP_024766380.1 and WP_047529632.1). We divide the number of identical residues by the full alignment length, including gaps.

## Software

[Foldseek](https://doi.org/10.1038/s41587-023-01773-0) · [TM-align](https://doi.org/10.1093/nar/gki524) · [tmtools](https://pypi.org/project/tmtools/0.3.0/) · [Biopython](https://doi.org/10.1093/bioinformatics/btp163) · [MAFFT](https://doi.org/10.1093/molbev/mst010)
