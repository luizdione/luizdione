# Luiz Dione B. De-Melo

**Full Professor at the Federal Institute of Rio de Janeiro (IFRJ), Brazil.**
Molecular biologist with a doctorate in Biophysics from UFRJ and a research background in *Trypanosoma cruzi* and *Leishmania*. I build software for diagnostics, omics analysis and research assessment, with an emphasis on results that other researchers can check.

[ORCID](https://orcid.org/0000-0003-2445-9943) · [Lattes](http://lattes.cnpq.br/2503582131532101) · [Molecular Genetics Laboratory, IFRJ](https://www.ifrj-crj-geneticamolecular.online/) · [luiz.melo@ifrj.edu.br](mailto:luiz.melo@ifrj.edu.br)

## Research software

| Tool | What it does | Try it | License |
|---|---|---|---|
| [LAMPrime](https://github.com/luizdione/LAMPrime_browser-based) | Browser-based LAMP primer designer. Sequences never leave the device. | [Web app](https://www.ifrj-crj-geneticamolecular.online/aplicativos/LAMPrime/LAMPrime.html) | MIT |
| [KANON-Index](https://github.com/luizdione/kanon-index) | Multidimensional alternative to the h-index that credits authorship structure and methodological sophistication. | [Calculator](https://www.ifrj-crj-geneticamolecular.online/kanon/html/kanon_index.html) · [Preprint](https://doi.org/10.2139/ssrn.6896838) | MIT |
| [Platform Ptn-Ptn & Ptn–Ligand Docking](https://github.com/luizdione/Platform_Ptn-Ptn_Ptn-Ligand_Docking) | Unified umbrella platform combining protein–ligand screening (AutoDock Vina, OpenMM MD, Boltz-2, ADMET, drug design) and a two-gate protein–protein confidence funnel (Boltz-2 scoring/ipSAE, HADDOCK3 refinement, CAPRI DockQ). | [Install & Docker Compose](https://github.com/luizdione/Platform_Ptn-Ptn_Ptn-Ligand_Docking#quick-start-docker) | Non-commercial |
| [Platform Multiomics](https://github.com/luizdione/Platform_multiomics) | Unified local multi-omics platform (genomics, epigenomics, transcriptomics, and ML) with Docker workers, provenance seals and classroom mode. | [Quick start](https://github.com/luizdione/Platform_multiomics#readme) | Non-commercial |
| [CoIP-MS / AP-MS Analysis](https://github.com/luizdione/Platform_Analysis_CoIP-MS-AP-MS) | Local platform (browser and Docker) for CoIP-MS and AP-MS analysis in the mouse proteome. | [Container](https://github.com/luizdione/Platform_Analysis_CoIP-MS-AP-MS/pkgs/container/platform_analysis_coip-ms-ap-ms) · [DOI](https://doi.org/10.5281/zenodo.24063134) | Non-commercial |
| [Platform_TBP](https://github.com/luizdione/Platform_TBP) | Surveillance of bovine parasitic diseases, combining PCR and LAMP results with climate data. | Source code | Non-commercial |
| [Soil Analyzer](https://github.com/luizdione/Software_Soil_Analyzer) | Turns a soil lab report into a liming and fertilization plan. | [Windows app](https://github.com/luizdione/Software_Soil_Analyzer/releases/latest) | Freeware |

*Non-commercial: free for personal use and teaching; research use requires the author's prior authorization by [email](mailto:luiz.melo@ifrj.edu.br); commercial use is not permitted. See each repository's `LICENSE`.*

### Container images

Published to the GitHub Container Registry, built by GitHub Actions.

```bash
docker pull ghcr.io/luizdione/platform_docking_suite:latest
docker pull ghcr.io/luizdione/ppi-haddock3:latest
docker pull ghcr.io/luizdione/platform_analysis_coip-ms-ap-ms:latest
```

The first two images power [Platform Ptn-Ptn & Ptn–Ligand Docking](https://github.com/luizdione/Platform_Ptn-Ptn_Ptn-Ligand_Docking) (protein–ligand module and HADDOCK3 PPI refinement engine). Each image carries only code and configuration — no research data — and is built from a git tag, so a version tag always maps to one commit.

## Independent software

Personal projects, developed without institutional affiliation.

| Tool | What it does | Try it | License |
|---|---|---|---|
| [LILO](https://github.com/luizdione/Platform_LILO_IA) | Fully local research assistant: Ollama, Open WebUI and an MCP tool bridge. | [Installer](https://github.com/luizdione/Platform_LILO_IA/releases/latest) | Non-commercial |
| [CEM](https://github.com/luizdione/Platform_CEM) | Backup, restore and migration of Claude Code environments. | [Installer](https://github.com/luizdione/Platform_CEM/releases/latest) | Non-commercial |

## What I work on

- Computational biology and multi-omics integration
- Molecular parasitology and host-parasite interaction (*Trypanosoma cruzi*, *Leishmania*)
- Molecular diagnostics
- Protein interactions and molecular docking
- Livestock genomics
- Scientometrics and research assessment
- AI agents for research, and reproducible open-source scientific software

**Languages:** Python, R
**Omics:** Nextflow, Snakemake, SAMtools, BCFtools, BEDTools, deepTools, HOMER, Bioconductor, SRA Toolkit
**Structure:** AutoDock Vina, OpenMM, GROMACS, Boltz, HADDOCK3
**Infrastructure and AI:** Docker, PyTorch, Ollama

## Collaboration

I welcome collaborations in molecular parasitology, diagnostics, omics analysis and research software. The best way to reach me is by [email](mailto:luiz.melo@ifrj.edu.br).
