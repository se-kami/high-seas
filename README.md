# High Seas

High Seas (a playful twist on "Hi-C's = High-thorughput Chromosomal Capture Techniques") is all about exploring the understudied chromosomal landscapes of important organisms.
![Project Logo Idea](./graphics/Project_logo_idea.png)
It is a project of The Biological Software Section of the Natural Sciences Club at Adam Mickiewicz University.

## Overview - wetlab

This repository will host all source code, documentation, and resources for the "Improving the genomic study of entomopathogenic strains of Bacillus thuringiensis with
chromosome conformation capture techniques for rational biopesticide design" project.

![Hi-C protocol diagram](./graphics/Hi-C-protocol.png)

*Figure: Hi‑C protocol overview.*

## Overview - drylab

The dry-lab workflow is based on [nf-core/hic v2.1.0](https://nf-co.re/hic/2.1.0/), included as the `hic` Git submodule. The upstream pipeline provides mapping, filtering, and contact-map generation.

### Current status and planned work

This repository currently contains the upstream pipeline submodule and project documentation. High Seas-specific parameter profiles and helper scripts are planned:

- Bacteria-specific presets for genome size, enzyme cut sites, and chromosome/plasmid references.
- Binning, normalization, and QC settings suited to bacterial Hi-C data.
- Toxic protein gene interaction detection and phage interaction screening.
- Documentation of local adaptations and their validation on bacterial datasets.

Servant, N., Ewels, P., Garcia, M. U., Talbot, A., Peltzer, A., & Miller, E. (2023). nf-core/hic: nf-core/hic v2.1.0. Zenodo.

## Getting Started

### Prerequisites

- Git, to clone this repository and its submodule.
- [Nextflow and a compatible Java runtime](https://www.nextflow.io/docs/latest/install.html). The pinned pipeline declares Nextflow 22.10.1 or later as its minimum requirement.
- Docker, installed and running, for the example below.
- Internet access to download the example inputs and container images.

### Installation

Clone the repository with its pinned pipeline submodule:

```bash
git clone --recurse-submodules https://github.com/mmcharchuta/high-seas.git
cd high-seas
```

If you already cloned the repository, initialize the submodule from the repository root:

```bash
git submodule update --init --recursive
```

### Run the upstream example

From the repository root, run the small example bundled with nf-core/hic:

```bash
nextflow run ./hic \
    -profile test,docker \
    --outdir ./results/nf-core-demo
```

The `test` profile supplies example inputs and parameters; `docker` runs the pipeline tools in containers. This example uses upstream yeast data to check the basic pipeline setup. Validation of the planned High Seas bacterial adaptations remains future work.

Results are written to `results/nf-core-demo`; see the [upstream output documentation](https://nf-co.re/hic/2.1.0/docs/output/) for details. Nextflow also creates a `work` directory and execution logs in the working directory. To resume an interrupted run, repeat the command with `-resume`, keeping the working directory and its Nextflow state.

For your own data, follow the [versioned nf-core/hic usage guide](https://nf-co.re/hic/2.1.0/docs/usage/) for the sample sheet, reference inputs, and parameters. High Seas-specific bacterial presets are not yet provided.

## Contributing

Contributions welcome! Please open an issue for discussion before sending significant changes. Follow the [contribution guidelines](CONTRIBUTING.md).

## License

This project is licensed under the MIT License (SPDX: MIT). The full text of the license is provided in [LICENSE.txt](LICENSE.txt).

Copyright (c) 2025 Mikołaj Mieszko Charchuta, Łukasz Kopeć

## Contact

Authors: Mikołaj Mieszko Charchuta, Łukasz Kopeć
