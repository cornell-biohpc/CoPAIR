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
    - [citeseq-cellranger-to-gsea](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/genomics/citeseq-cellranger-to-gsea) — A guided single-cell workflow that processes multi-sample CITE-seq or RNA-only data through QC, clustering, pseudobulk differential expression, and pathway enrichment. (Last modified: 2026-11-30 17:29 EST)
    - [nascent-transcriptome-analysis](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/genomics/nascent-transcriptome-analysis) — Processes PRO-seq and GRO-seq nascent-transcriptome data to quantify active transcription, identify transcriptionally engaged regions, and produce genome-wide analysis outputs for researchers. (Last modified: 2026-11-30 17:29 EST)
    - [nascent-transcriptome-initiation-model](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/genomics/nascent-transcriptome-initiation-model) — Routes requests for cap-selected nascent RNA initiation models, sequencing fitting, fine-tuning, and planned interpretation or variant-effect analyses into the appropriate downstream skill. (Last modified: 2026-11-30 17:29 EST)
    - [nascent-transcriptome-initiation-model-fine-tuning](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/genomics/nascent-transcriptome-initiation-model-fine-tuning) — Fine-tunes the original nine-member LCL CLIPNET PyTorch ensemble on verified human PRO-cap or GRO-cap data, preserving the parent model when validation is not improved. (Last modified: 2026-11-30 17:30 EST)
    - [nascent-transcriptome-initiation-model-fitting](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/genomics/nascent-transcriptome-initiation-model-fitting) — Evaluates how well CLIPNET fits human PRO-cap or GRO-cap initiation data, comparing held-out predictions with replicate agreement and writing a manifest for downstream analysis. (Last modified: 2026-11-30 17:30 EST)
    - [pygv-browser-shots](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/genomics/pygv-browser-shots) — Creates reproducible genome-browser figures from genomic intervals, signal tracks, and annotations using PyGV and Matplotlib, with batch rendering and per-element manifests.
    - [sc-target-agent](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/genomics/sc-target-agent) — Auditable scRNA-seq and snRNA-seq target discovery pipeline that ranks condition-associated genes or druggable targets, with critic flags and optional frozen answer keys.
- **proteomics-metabolomics** — proteomics, metabolomics, mass spectrometry, and related analyses
    - [fragpipe-bioslurm](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/proteomics-metabolomics/fragpipe-bioslurm) — Runs FragPipe/MSFragger DDA searches on the BioHPC BioSLURM cluster and returns fixed peptide-led QC metrics, reports, and identification counts. (Last modified: 2026-11-30 17:30 EST)
    - [fragpipe-license-tools-install](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/proteomics-metabolomics/fragpipe-license-tools-install) — Installs MSFragger, IonQuant, and diaTracer into a user’s writable FragPipe on BioSLURM from approved zips or a verified licence-key Bioconda route, then confirms a dry-run pass. (Last modified: 2026-11-30 17:30 EST)
    - [fragpipe-quant-stats](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/proteomics-metabolomics/fragpipe-quant-stats) — Differential abundance analysis for finished FragPipe quantitative runs, with limma statistics, FDR control, STRING/GO enrichment, spreadsheets, and an interactive results page. (Last modified: 2026-11-30 17:30 EST)
    - [proteomics-dia-core-toolkit-v4](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/proteomics-metabolomics/proteomics-dia-core-toolkit-v4) — A companion file store for proteomics DIA workflows, containing embedded search, launcher, downstream analysis, design, statistics, integrity, and QC scripts.
    - [proteomics-dia-report-toolkit-v4](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/proteomics-metabolomics/proteomics-dia-report-toolkit-v4) — Companion file store for proteomics DIA analysis, containing embedded scripts for PDF and PowerPoint reports, Excel exports, heatmaps, multivariate analysis, GO, STRING, XIC plots, and HTML viewing.
    - [proteomics-genericdia-diann-fragpipe-v4](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/proteomics-metabolomics/proteomics-genericdia-diann-fragpipe-v4) — An open-to-all workflow analyzes Thermo DIA proteomics raw files with DIA-NN or FragPipe on BioSLURM, then performs QC, differential abundance, enrichment, and reporting.
- **imaging** — microscopy, image analysis, segmentation, quantification, and related workflows
    - _No skills yet_
- **structural-biology** — protein structure, structural biology, AlphaFold-related workflows, and related analyses
    - [ppi-analysis](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-analysis) — Computes and assembles finished or interim PPI screen results, generating scores, plots, workbooks, interface summaries, citations, localization, and the `_RESULTS` folder.
    - [ppi-colabfold](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-colabfold) — Stage 3 of the ppi-screens workflow runs ColabFold 1.6.3 AlphaFold2-Multimer protein-protein interaction screens on local BioHPC GPUs, with estimates and workbook analysis.
    - [ppi-fold-bioslurm](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-fold-bioslurm) — Stages a PPI screen on BioHPC bioslurm into one Slurm submission chain, handling search, folding, continuations, and analysis on cbsugpu06 or cbsugpu10.
    - [ppi-fold-reserved-node](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-fold-reserved-node) — Orchestrates reserved BioHPC GPU-node PPI screens, covering setup, sizing, detached resumable runs, queueing, and container-based OpenFold or AlphaFold 3 workflows.
    - [ppi-msa-templates](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-msa-templates) — Builds stage-2 PPI screen inputs by generating MSAs and PDB templates, estimating and running searches, managing template stores, and validating cutoff-based template counts.
    - [ppi-read-results](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-read-results) — Interprets combined PPI screen workbooks by ranking hits, checking controls, and explaining interface metrics, run variability, and likely real binders.
    - [ppi-screen-design](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-screen-design) — Plans a protein-protein interaction screen by capturing design choices, estimating size and logistics, and writing the approved design summary files.
    - [ppi-screen-inputs](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-screen-inputs) — Builds and validates stage-1 protein-protein interaction screen inputs from an approved design, including ligands, bait reuse, and input quality control.
    - [ppi-screen-status](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-screen-status) — Read-only status reporting for PPI screens, summarizing completion, ETA, logs, failures, and Slurm queue state across BioHPC runs.
    - [ppi-screens](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/ppi-screens) — Routes a BioHPC protein-protein interaction structure-prediction screen from design through folding, analysis, and results interpretation across multiple engines.
    - [protsviz](https://github.com/Cornell-BioHPC/copair-skills-incubator/tree/main/skills/structural-biology/protsviz) — ProtsViz turns a folder of protein structure predictions into a browsable, live gallery with confidence-aware 3D views, publication-ready figures, and shareable links. (Last modified: 2026-11-22 14:00 EST)

</div>

---

*Updating this page: add a bullet under the correct category when a skill is added, update the description if a skill's `SKILL.md`/`README.md` changes, and move a skill's bullet from the Incubator section to the curated section when it is promoted.*
