# Anatomical and Functional Organization of Exner’s Area in Writing and Reading and Its Evolutionary Basis

## Overview

This repository provides the research data supporting the findings reported in our study investigating the anatomical and functional organization of Exner's area in writing and reading, as well as its evolutionary basis.

The shared datasets include anatomical masks, subregional parcellation results, task-evoked activation values, resting-state functional connectivity (RSFC) maps, and connectivity measures between Exner's subregions and 12 target regions across adults, children, and macaques.

## Data Organization

The repository is organized according to the experiments conducted in the study.

### Experiment 1: Tractography-based parcellation of Exner’s area in humans

This experiment investigated the anatomical organization of Exner's area and its subregional parcellation.

The shared data include:

- `Exner's area_mask_human`: Anatomical mask of Exner's area in humans.
- `Exner's area_2_subregions_human_adults`: Parcellation results identifying the two subregions of Exner's area in adults.
- `Exner's area_2_subregions_human_children`: Parcellation results identifying the two subregions of Exner's area in children.
- `Human participant information-fMRI dataset`: Participant information associated with the human fMRI dataset.

### Experiment 2a: Functional dissociation in task-evoked activation

This experiment examined the functional responses of Exner's subregions during handwriting and reading tasks.

The shared data include:

- `Handwriting_activation`: Task-evoked activation values associated with the handwriting task.
- `Reading_activation`: Task-evoked activation values associated with the reading task.

### Experiment 2b: Functional dissociation of functional connectivity fingerprints

This experiment investigated the resting-state functional connectivity patterns of the anterior and posterior subregions of Exner's area.

The shared data are organized into two groups:

- `adults/`: Resting-state functional connectivity maps in adults.
- `children/`: Resting-state functional connectivity maps in children.

The available maps include:

- `EAa`: Resting-state functional connectivity map of the anterior subregion of Exner's area.
- `EAp`: Resting-state functional connectivity map of the posterior subregion of Exner's area.
- `EAp-EAa`: Contrast map representing the difference in resting-state functional connectivity between the posterior and anterior subregions.

### Experiment 3a: Cross-species comparisons of anatomical parcellation and RSFC patterns

This experiment involved the parcellation of the macaque homologous region into two subregions, followed by cross-species comparisons of resting-state functional connectivity patterns between humans and macaques.

The shared data include:

- `Exner's area_mask_macaque`: Anatomical mask of the macaque homologous region.
- `Exner's area_2_subregions_macaque`: Parcellation results identifying two subregions of the macaque homologous region.
- `RSFC_unthreshold-Tmap_macaque/`: Unthresholded RSFC t-maps of the macaque subregions.
- `RSFC_data`: RSFC data for cross-species comparisons.

## Data Availability

The datasets shared in this repository support the main findings reported in the associated publication. No custom analysis code was developed specifically for this study; therefore, this repository focuses on sharing the research data.

## Contact

For questions or inquiries regarding the shared data, please contact the corresponding authors:

- **Prof. Jiaojian Wang:** jiaojianwang@uestc.edu.cn
- **Prof. Yang Yang:** yangyang@psych.ac.cn
