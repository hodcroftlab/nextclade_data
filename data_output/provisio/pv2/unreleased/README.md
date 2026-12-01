# Poliovirus 2 dataset with reference Sabin 2

| Key                  | Value                                                                 |
|----------------------|-----------------------------------------------------------------------|
| authors              | [Alejandra González-Sánchez](https://eve-lab.org/people/alejandra-gonzalez-sanchez/), [Keno Strotjohann](https://eve-lab.org/people/keno-strotjohann/), [Emma B. Hodcroft](https://eve-lab.org/people/emma-hodcroft/)                                                |
| name                 | Poliovirus 2                                                        |
| reference            | [AY184220.1](https://www.ncbi.nlm.nih.gov/nuccore/AY184220.1)         |
| workflow             | https://github.com/enterovirus-phylo/nextclade_pv2                         |
| path                 | `TBD`                                                                 |
| origin classification    |  Sabin-like/VDPV or nOPV                                                                |

## Scope of this dataset

Based on the full genome sequence, this dataset uses the [AY184220.1](https://www.ncbi.nlm.nih.gov/nuccore/AY184220.1) as reference genome. It provides a framework for quality control, clade assignment, and mutation calling. The tree is rooted using the Sabin 1 [AY184219.1](https://www.ncbi.nlm.nih.gov/nuccore/AY184219.1) and Sabin 3 [AY184221.1](https://www.ncbi.nlm.nih.gov/nuccore/AY184221.1) vaccine strains as outgroup. The dataset is meant for classifying PV1 sequences by origin (Sabin-like/VDPV or nOPV), mutation analysis, quality control, and phylogenetic placement.

## Features TBD

This dataset supports:

- Origin classification (Sabin-like/VDPV or nOPV), named as clade
- Phylogenetic placement
- Sequence quality control (QC)


## Classification of poliovirus type 2

This dataset does not define clades or genotypes, although the classification is under de `Clade` label. Instead, each sequence is assigned to one of two groups:

* **Sabin-like/VDPV:** viruses of vaccine origin, i.e. close to the Sabin 2 strain or vaccine-derived poliovirus that has diverged from it.
* **nOPV:** viruses of vaccine origin, i.e. derived from the novel oral polio vaccine.

The assignment is inferred from where a query sequence is placed on the reference tree. Sequences placed between the two groups, or on long branches, should be interpreted with caution. This is not a replacement for the laboratory and epidemiological criteria used for formal poliovirus classification.

*Note: VP1 sequences or partial capsid sequences are similar between nOPV and Sabin-like/VDPV and three placement should be interpreted with caution.*

## Reference types

This dataset includes several reference points used in analyses:
- *Reference:* Sabin 2 (AY184220.1). Used for mutation calling and as the coordinate system of the dataset.

- *Parent:* The nearest ancestral node of a query sequence in the tree. Mutations are called relative to this node to show branch-specific changes.

- *Clade founder:* The inferred ancestral node defining the origin (e.g., Sabin-like/VDPV or nOPV). Mutations "since clade founder" describe changes that define that origin.

- *Sabin 1 (AY184219) and Sabin 3 (AY184221):* Vaccine strains included in the tree as alternative references. They can be selected in Nextclade Web to call mutations relative to Sabin 1 or Sabin 3 instead of Sabin 2 (useful for recombinant forms detection). They also serve as the outgroup used to root the tree.

## Issues & Contact
- For questions or suggestions, please [open an issue](https://github.com/enterovirus-phylo/dataset-template-inferred-root/issues).

## What is a Nextclade dataset?

A Nextclade dataset includes the reference sequence, genome annotations, tree, clade definitions, and QC rules. Learn more in the [Nextclade documentation](https://docs.nextstrain.org/projects/nextclade/en/stable/user/datasets.html).
