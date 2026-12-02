# Poliovirus 1 dataset

| Key                  | Value                                                                 |
|----------------------|-----------------------------------------------------------------------|
| authors              | [Alejandra González-Sánchez](https://eve-lab.org/people/alejandra-gonzalez-sanchez/), [Keno Strotjohann](https://eve-lab.org/people/keno-strotjohann/), [Emma B. Hodcroft](https://eve-lab.org/people/emma-hodcroft/)                                                |
| name                 | Poliovirus 1                                                        |
| reference            | [AY184219.1](https://www.ncbi.nlm.nih.gov/nuccore/AY184219.1)         |
| workflow             | https://github.com/hodcroftlab/nextclade_pv1                         |
| path                 | `provisio/pv1`                                                                 |
| origin classification    |  Sabin-like/VDPV or WPV                                                                |

## Scope of this dataset

Based on the full genome sequence, this dataset uses the Sabin strain ([AY184219.1](https://www.ncbi.nlm.nih.gov/nuccore/AY184219.1)) as reference genome. It provides a framework for quality control, clade assignment, and mutation calling. The tree is rooted using the Sabin 2 [AY184220.1](https://www.ncbi.nlm.nih.gov/nuccore/AY184220.1) and Sabin 3 [AY184221.1](https://www.ncbi.nlm.nih.gov/nuccore/AY184221.1) vaccine strains and an inferred EV-C sequence as outgroup. The dataset is meant for classifying PV1 sequences by origin (Sabin-like/VDPV or WPV), mutation analysis, quality control, and phylogenetic placement.

## Features

This dataset supports:

- Origin classification (Sabin-like/VDPV or WPV for PV1, PV2, PV3, EV-C), named as clade
- Phylogenetic placement
- Sequence quality control (QC)


## Classification of poliovirus type 1

This dataset does not define clades or genotypes, although the classification is under de `Clade` label. Instead, each sequence is assigned to one of two groups:

* **Sabin-like/VDPV:** viruses of vaccine origin, i.e. close to the Sabin 1 strain or vaccine-derived poliovirus that has diverged from it.
* **WPV:** wild poliovirus type 1.
* **PV2:** poliovirus type 2.
* **PV3:** poliovirus type 3.
* **EV-C:** enterovirus C.

The assignment is inferred from where a query sequence is placed on the reference tree. Sequences placed between the two groups, or on long branches, should be interpreted with caution. This is not a replacement for the laboratory and epidemiological criteria used for formal poliovirus classification.

### Why PV2, PV3 and an inferred EV-C sequence are included

All poliovirus serotypes belong to the species *Enterovirus C*, and the members of this species share a substantial degree of sequence similarity. Because of this, a sequence that is not actually PV1 (another poliovirus serotype, or a non-polio enterovirus C) can still align well against the PV1 reference and be placed somewhere on the tree. Without additional labels, such a sequence would be forced into one of the PV1 groups and reported as PV1.

Adding PV2, PV3 and an inferred EV-C sequence to the reference tree gives these sequences a more appropriate place to be assigned. If one of them is analysed with this dataset, it is labelled as PV2, PV3 or EV-C instead of being misassigned to Sabin-like/VDPV or WPV, which makes the output easier to interpret and reduces the risk of false PV1 calls.

## Reference types

This dataset includes several reference points used in analyses:
- *Reference:* Sabin 1 (AY184219.1). Used for mutation calling and as the coordinate system of the dataset.

- *Parent:* The nearest ancestral node of a query sequence in the tree. Mutations are called relative to this node to show branch-specific changes.

- *Clade founder:* The inferred ancestral node defining a origin (e.g., Sabin-like/VDPV or WPV). Mutations "since clade founder" describe changes that define that origin.

- *Sabin 2 (AY184220) and Sabin 3 (AY184221):* Vaccine strains included in the tree as alternative references. They can be selected in Nextclade Web to call mutations relative to Sabin 2 or Sabin 3 instead of Sabin 1 (useful for recombinant forms detection). They also serve as the outgroup used to root the tree.

## Issues & Contact
- For questions or suggestions, please [open an issue](https://github.com/enterovirus-phylo/dataset-template-inferred-root/issues).

## What is a Nextclade dataset?

A Nextclade dataset includes the reference sequence, genome annotations, tree, clade definitions, and QC rules. Learn more in the [Nextclade documentation](https://docs.nextstrain.org/projects/nextclade/en/stable/user/datasets.html).
