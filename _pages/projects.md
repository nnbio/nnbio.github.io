---
title: "Projects"
permalink: /projects/
excerpt: "Selected public work in microbial genomics, antimicrobial resistance, and machine learning."
author_profile: true
---

Selected public work in microbial genomics, antimicrobial resistance, and machine learning.
{: .page__lead }

## Bacterial isolate genomics workflow

**In progress** · Snakemake, Pixi, Quarto

A reproducible clinical microbiology workflow that takes bacterial isolates, starting with *Klebsiella pneumoniae*, from raw reads to interpretable genomic results. The pipeline covers read QC, species identification, assembly QC, typing, AMR and plasmid profiling, and recombination-aware outbreak phylogenomics. It is being built as a portable Snakemake + Pixi project with validation and a Quarto report.

**Includes:** species ID, assembly QC, MLST & Kleborate, AMRFinderPlus, MOB-suite, and phylogenomics.

[View on GitHub →](https://github.com/nnbio/isolate-genomics-smk){: .btn .btn--primary }
