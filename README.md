# Diatom Metabarcoding Workflow

A reproducible bioinformatics workflow under development for
18S rRNA metabarcoding-based assessment of benthic diatom
biodiversity and community structure.

## Project Status

**Under active development**

This repository is being progressively developed as an
open scientific and educational resource. The complete
workflow has not yet been released or independently validated.

## Scientific Background

Benthic diatoms are important components of aquatic
ecosystems, contributing to primary production, nutrient
cycling, and ecological functioning.

High-throughput sequencing of the 18S rRNA gene provides
opportunities to investigate diatom diversity and community
composition beyond conventional morphology-based approaches.

However, molecular biodiversity assessment requires careful
bioinformatics processing, taxonomic interpretation,
statistical analysis, and transparent methodological
documentation.

This project aims to provide a structured and reproducible
framework for these analytical procedures.

## Objectives

- Document bioinformatics procedures for processing
  18S rRNA metabarcoding data.
- Support ASV-based analysis of benthic diatom communities.
- Document taxonomic classification using reference databases.
- Provide analytical approaches for assessing community
  composition and diversity.
- Support transparent and reproducible ecological analysis.
- Provide reusable resources for researchers and students.

## Scope

The workflow focuses on:

- Environmental eukaryotic metabarcoding
- The 18S rRNA V4 region
- Illumina paired-end sequencing data
- Amplicon sequence variants (ASVs)
- Diatom-focused taxonomic analysis
- Community composition and diversity
- Ecological statistics and scientific visualization

## Planned Analytical Workflow

1. Sequence data import
2. Sequence quality assessment
3. DADA2 denoising and ASV inference
4. Taxonomic classification using PR2
5. Diatom-specific taxonomic filtering
6. Multiple sequence alignment and phylogenetic inference
7. Community composition analysis
8. Alpha diversity analysis
9. Beta diversity analysis
10. Ecological statistical analysis
11. Scientific visualization and interpretation

## Software and Resources

| Tool | Intended application |
|---|---|
| QIIME 2 | Amplicon sequence analysis |
| Galaxy | Bioinformatics workflow execution |
| DADA2 | Sequence denoising and ASV inference |
| PR2 | Eukaryotic rRNA taxonomic reference database |
| MAFFT | Multiple sequence alignment |
| FastTree | Phylogenetic tree inference |
| R / RStudio | Statistical analysis and visualization |
| vegan | Community ecology analysis |
| ggplot2 | Scientific visualization |

Software versions, database releases, analytical parameters,
and dependencies will be documented as the workflow develops.

## Repository Structure

| Directory | Purpose |
|---|---|
| `docs/` | Scientific and technical documentation |
| `workflows/` | Galaxy and QIIME 2 workflows |
| `scripts/` | Analytical scripts |
| `data/` | Demonstration datasets |
| `metadata/` | Sample metadata templates |
| `results/` | Example analytical outputs |
| `figures/` | Scientific visualizations |
| `references/` | Scientific references and citations |

## Reproducibility and Data Availability

This project is designed to support reproducible research
and the FAIR guiding principles.

The repository will progressively document:

- Software and database versions
- Analytical parameters
- Input and output file formats
- Sample metadata requirements
- Workflow execution procedures
- Example datasets and expected outputs

Only appropriately licensed public datasets or synthetic
demonstration data will be included during initial development.

Unpublished research data are not included.

## Intended Audience

- Marine microbiologists
- Diatom researchers
- Molecular ecologists
- Environmental genomics researchers
- Bioinformatics students and researchers

## Limitations

Taxonomic resolution depends on the selected genetic marker,
reference database coverage, sequence quality, and analytical
parameters.

Species-level assignments should be interpreted cautiously.
ASVs do not necessarily correspond to individual biological
species, and relative read abundance should not be interpreted
as absolute organism abundance.

The workflow may require adaptation to different sequencing
platforms, genetic markers, and environmental datasets.

## Citation

Formal citation information and versioned releases will
be provided as the project develops.

## License

Licensing information will be provided before the first
formal release.

## Maintainer

**Abrar Alindonosi, PhD**

Microbiology | Marine Biodiversity | Diatom Research |
Environmental Genomics | Bioinformatics

GitHub: https://github.com/abraralindonosi
