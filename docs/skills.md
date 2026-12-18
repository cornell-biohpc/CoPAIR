# CoPAIR Skills

CoPAIR develops reusable AI-enabled research skills that capture successful research workflows and best practices.

Skills live in two private GitHub repositories. Skill names and short descriptions are published here so anyone can see what exists; the links themselves only resolve for people with access to the `Cornell-BioHPC` organization.

- **[CoPAIR Skills](https://github.com/Cornell-BioHPC/copair-skills)** — reviewed skills that have progressed beyond early experimentation and are suitable for broader reuse.
- **[CoPAIR Skills Incubator](https://github.com/Cornell-BioHPC/copair-skills-incubator)** — experimental skills, prototypes, and work in progress.

A skill typically starts in the Incubator and is promoted to the curated repository once it has been tested and reviewed.

<div class="skills-section skills-curated" markdown="1">

## CoPAIR Skills (curated)

Reviewed, documented skills ready for broader reuse. No skills have been promoted here yet.

- **general** — cross-cutting research, AI, reproducibility, BioHPC, BioSlurm, workflow, and scientific-computing skills
    - _No skills yet_
- **genomics** — genomics, transcriptomics, epigenomics, sequencing, and related analyses
    - _No skills yet_
- **proteomics-metabolomics** — proteomics, metabolomics, mass spectrometry, and related analyses
    - _No skills yet_
- **imaging** — microscopy, image analysis, segmentation, quantification, and related workflows
    - _No skills yet_
- **structural-biology** — protein structure, structural biology, AlphaFold-related workflows, and related analyses
    - _No skills yet_

</div>

<div class="skills-section skills-incubator" markdown="1">

## CoPAIR Skills Incubator (experimental)

Skills under active development and testing. Presence here does not imply scientific validation — check each skill's own status.

- **general** — cross-cutting research, AI, reproducibility, BioHPC, BioSlurm, workflow, and scientific-computing skills
    - [copair-skill-creator](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/general/copair-skill-creator) — A CoPAIR-focused tool for creating, validating, and packaging portable research Agent Skills with metadata, examples, evaluations, and reproducible scaffolds.
    - [cornell-ai-data-risk-check](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/general/cornell-ai-data-risk-check) — A conversational assessment tool helps Cornell researchers classify data and AI-sharing risks for research materials, code, logs, and controlled-access datasets without inspecting the content.
- **genomics** — genomics, transcriptomics, epigenomics, sequencing, and related analyses
    - [citeseq-cellranger-to-gsea](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/genomics/citeseq-cellranger-to-gsea) — Processes one whole multi-sample single-cell dataset from cellranger output or Seurat object through QC, clustering, pseudobulk DESeq2, and GSEA with optional CITE-seq steps.
    - [nascent-transcriptome-analysis](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/genomics/nascent-transcriptome-analysis) — Analyzes PRO-seq or GRO-seq nascent transcriptome data to quantify transcriptional activity, identify active genes and regulatory regions, and generate researcher-ready summary outputs. (Last modified: 2026-12-17 20:07 EST)
    - [nascent-transcriptome-initiation-model](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/genomics/nascent-transcriptome-initiation-model) — Routes requests for PRO-cap or GRO-cap initiation models, fitting, interpretation, and variant effect prediction, coordinating the appropriate downstream analysis steps in order. (Last modified: 2026-12-17 20:07 EST)
    - [nascent-transcriptome-initiation-model-fine-tuning](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/genomics/nascent-transcriptome-initiation-model-fine-tuning) — Fine-tunes the original nine-member LCL CLIPNET ensemble on checked human PRO-cap or GRO-cap data, preserving the parent model if validation does not improve. (Last modified: 2026-12-17 20:07 EST)
    - [nascent-transcriptome-initiation-model-fitting](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/genomics/nascent-transcriptome-initiation-model-fitting) — Evaluates whether CLIPNET fits human PRO-cap or GRO-cap initiation data by scoring held-out chromosomes, comparing replicate agreement, and writing a handoff manifest. (Last modified: 2026-12-17 20:07 EST)
    - [pygv-browser-shots](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/genomics/pygv-browser-shots) — Creates reproducible genome-browser figures from genomic intervals, signal tracks, and annotations using PyGV and Matplotlib, with batch rendering and per-element manifests.
    - [sc-target-agent](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/genomics/sc-target-agent) — Auditable scRNA-seq and snRNA-seq target discovery pipeline that ranks condition-associated genes or druggable targets, with critic flags and optional frozen answer keys.
- **proteomics-metabolomics** — proteomics, metabolomics, mass spectrometry, and related analyses
    - [fragpipe-bioslurm](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/proteomics-metabolomics/fragpipe-bioslurm) — Runs FragPipe/MSFragger DDA searches on the BioHPC BioSLURM cluster and returns a standardized peptide-first QC metric set for reproducible proteomics reporting.
    - [fragpipe-license-tools-install](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/proteomics-metabolomics/fragpipe-license-tools-install) — Installs or upgrades MSFragger, IonQuant and diaTracer into a user-owned FragPipe on BioSLURM, then verifies the setup with a dry-run.
    - [fragpipe-quant-stats](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/proteomics-metabolomics/fragpipe-quant-stats) — Differential abundance analysis for finished FragPipe quantitative runs, with limma statistics, FDR control, STRING networks, GO enrichment, and an interactive results page. (Last modified: 2026-12-17 20:07 EST)
    - [proteomics-dia-core-toolkit-v4](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/proteomics-metabolomics/proteomics-dia-core-toolkit-v4) — A companion file store for proteomics DIA workflows, containing embedded search, launcher, downstream analysis, design, statistics, integrity, and QC scripts.
    - [proteomics-dia-report-toolkit-v4](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/proteomics-metabolomics/proteomics-dia-report-toolkit-v4) — Companion file store for proteomics DIA analysis, containing embedded scripts for PDF and PowerPoint reports, Excel exports, heatmaps, multivariate analysis, GO, STRING, XIC plots, and HTML viewing.
    - [proteomics-genericdia-diann-fragpipe-v4](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/proteomics-metabolomics/proteomics-genericdia-diann-fragpipe-v4) — An open-to-all workflow analyzes Thermo DIA proteomics raw files with DIA-NN or FragPipe on BioSLURM, then performs QC, differential abundance, enrichment, and reporting.
- **imaging** — microscopy, image analysis, segmentation, quantification, and related workflows
    - _No skills yet_
- **structural-biology** — protein structure, structural biology, AlphaFold-related workflows, and related analyses
    - [ppi-analysis](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-analysis) — Computes and assembles finished or interim PPI screen results, including scores, plots, localization, citations, and the consolidated `_RESULTS` folder. (Last modified: 2026-12-11 17:00 EST)
    - [ppi-colabfold](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-colabfold) — Stage 3 of the ppi-screens workflow uses ColabFold 1.6.3 to fold protein bait-versus-prey interaction screens with local MSA and template searches. (Last modified: 2026-12-11 17:00 EST)
    - [ppi-fold-bioslurm](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-fold-bioslurm) — Stages a PPI screen on BioHPC bioslurm as a single Slurm submission chain with search, folding, analysis, and optional continuations. (Last modified: 2026-12-11 17:00 EST)
    - [ppi-fold-reserved-node](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-fold-reserved-node) — Manages staged PPI screens on reserved BioHPC GPU nodes, including setup, sizing, resumable detached runs, queueing, and adding predictions during an active screen. (Last modified: 2026-12-11 17:00 EST)
    - [ppi-follow-up-screen](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-follow-up-screen) — Refolds a top-ranked subset from an AF3-family PPI screen with the opposite weight family, producing a smaller follow-up workbook and orthogonal comparison. (Last modified: 2026-12-11 17:00 EST)
    - [ppi-msa-templates](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-msa-templates) — Builds stage-2 PPI screen inputs by generating or reusing MSAs and PDB templates, with database, cutoff, estimate, and refilter validation. (Last modified: 2026-12-11 17:00 EST)
    - [ppi-read-results](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-read-results) — Reads a finished PPI screen workbook and explains which predicted interfaces are supported by controls, hit rankings, chain-pair evidence, and run-to-run variation. (Last modified: 2026-12-11 17:00 EST)
    - [ppi-screen-design](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-screen-design) — Plans a PPI screening design by recording biological scope, logistics, controls, and resource trade-offs before any inputs, searches, or GPU runs are started. (Last modified: 2026-12-11 17:00 EST)
    - [ppi-screen-inputs](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-screen-inputs) — Builds and quality-checks PPI screen pair-input files from an approved design, including AlphaPulldown or sequence-based inputs, ligands, bait reuse, and added pairs. (Last modified: 2026-12-11 17:00 EST)
    - [ppi-screen-status](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-screen-status) — Read-only stage 4 reporting for PPI screens, summarizing completion, ETA, failures, memory issues, and Slurm job status across supported engines. (Last modified: 2026-12-11 17:00 EST)
    - [ppi-screens](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-screens) — Routes BioHPC protein-protein interaction structure-prediction screens, preserving shared rules, scripts, references, and stage selection across the ppi-screens family. (Last modified: 2026-12-11 17:00 EST)
    - [protsviz](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/protsviz) — ProtsViz turns a folder of protein structure predictions into a browsable, live gallery with confidence-aware 3D views, publication-ready figures, and shareable links. (Last modified: 2026-11-22 14:00 EST)

</div>

---

*Updating this page: add a bullet under the correct category when a skill is added, update the description if a skill's `SKILL.md`/`README.md` changes, and move a skill's bullet from the Incubator section to the curated section when it is promoted.*
