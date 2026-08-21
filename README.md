# Hi, I'm Jagadrupa Sahoo 👋

**Computational biology · Machine learning · Modelling of neural and biological systems**

I build models of high-dimensional biological data — and I care most about the point where a
statistical model stops merely *describing* a system and starts saying something *mechanistic*
about how it works.

My background is quantitative biology: a BSc in Biotechnology (Gold Medallist, CGPA 9.51/10)
and an MSc in Bioinformatics and Systems Biology from the University of Manchester (Distinction),
followed by two years of doctoral-level research at the Technical University of Munich spanning
genomics, protein structure, metabolic modelling and deep learning on raw sequencing signal.

The direction I'm moving in is from statistical models of biological systems toward
**mechanistic, dynamical models of neural systems** — neural coding, network dynamics, and
inference on noisy continuous signals.

---

## 🧠 How I work

```mermaid
flowchart LR
    A["Biological<br/>question"] --> B["High-dimensional<br/>measurement"]
    B --> C["Latent structure<br/>clustering · embedding"]
    C --> D["Model<br/>statistical · dynamical · network"]
    D --> E["Mechanism<br/>a falsifiable claim"]
    E --> F["Validation<br/>held-out data · external cohort"]
    F -->|survives| G["Result"]
    F -->|fails| A
```

The step I refuse to skip is **F**. A model that fits is not a finding; a finding is what survives
a held-out tissue region, an independent cohort, and a deliberate attempt to break it.

---

## 🔬 Featured work

### [Spatial transcriptomics of the Alzheimer's disease cortex](https://github.com/sahoo2000/Spatial_Alzheimers_AI_project)

10x Xenium *in situ* spatial transcriptomics of human cortex — a matched Alzheimer's section
(~45,000 cells) against a healthy control (~24,000 cells), processed in the same run, with
single-cell resolution and preserved (x, y) coordinates.

The pipeline runs from raw QC through clustering and cell-type annotation to supervised
classification, then into spatially explicit analysis: Moran's I, neighbourhood enrichment,
spatially variable genes, pathology zoning, cell–cell co-occurrence, OPC→oligodendrocyte
pseudotime, differential co-expression, and transcriptional noise.

Two results I'd point to:

- **The oligodendrocyte lineage is the dominant axis of disruption** — nearly doubling in
  proportion while becoming markedly more spatially self-segregated, developmentally arrested,
  and losing coherence in its myelin gene programme. The myelin module doesn't simply decline:
  it *fragments*, with `MOBP` gaining spatial structure while `CLDN11`, `OPALIN` and `CNDP1`
  lose most of theirs, and the three strongest co-expression decouplings in the panel all
  falling among myelin genes.
- **Cross-section transfer is asymmetric.** A classifier trained on diseased tissue generalises
  to healthy tissue considerably better than the reverse, consistently across every model family
  tested — a modelling metric that reads as a statement about directional loss of structure.

The write-up is deliberate about what *doesn't* hold: a differential-expression result that is
~99% one-directional and is reported as a detection-depth artifact rather than biology; a
marker-score comparison confounded by non-identical gene panels; and several places where the
analysis notebooks' own prose disagrees with their plotted output, corrected against the figures.

`Python` · `Scanpy` · `Squidpy` · `scikit-learn` · `PyTorch` — externally validated against the
SEA-AD brain cell atlas.

---

### Impact of *Desulfovibrio* spp. and sulfur metabolism on the pathogenesis of chronic intestinal inflammation and colitis-associated cancer

**Doctoral research · Technical University of Munich · CRC 1371 · 2023–2025**

How diet expands hydrogen-sulfide-producing *Desulfovibrio* in the gut, and how that shifts
chronic intestinal inflammation toward tumorigenesis. Presented as a talk at the Seeon Conference
and the CRC 1371 Annual Retreat.

All four strands below sit on the same organism and the same set of sulfur-pathway proteins,
approached from a different level of description each time.

- **Genomics** — assembly and binning of *Desulfovibrio* genomes from metagenomic sequencing, with
  HMM-based annotation of sulfur-metabolism pathways to quantify dissimilatory sulfate-reduction
  and H₂S-production capacity across communities and dietary conditions.
- **Protein structure** — structure prediction and structural modelling of the sulfur-pathway
  enzymes those genomes encode (AlphaFold and related tools), characterising the proteins that
  carry each step of the reduction pathway.
- **Metabolic modelling** — genome-scale metabolic reconstruction and constraint-based flux
  analysis of *Desulfovibrio*, predicting sulfide output and interaction dynamics under defined
  nutrient conditions.
- **Methylation analysis** — detecting DNA methylation directly from raw nanopore current and
  predicting the sequence motifs recognised by the underlying methyltransferases, mapping
  *Desulfovibrio* epigenomes alongside their genomes.
- Reproducible, containerised **Nextflow / Snakemake** pipelines on SLURM clusters, end to end
  over terabyte-scale datasets.

---

### Shared genetic architecture of congenital heart and chronic kidney disease — MSc research, University of Manchester

Congenital heart disease and chronic kidney disease co-occur more often than chance. The usual
explanation is that one causes the other through hypertension. This project asked whether there is
a *shared genetic* component underneath the comorbidity, and — if so — whether it survives
adjustment for the clinical pathways that would otherwise explain it away.

**Building the gene set.** 40 genes assembled from DisGeNET (curated gene–disease associations),
ClinGen (expert-curated clinical validity) and GeDiPNet (integrated, non-redundant associations),
then characterised for expression and regulation: GTEx for expression across heart and kidney
tissue and for eQTLs, TCGA Hub for additional expression, and the UCSC Genome Browser GTEx track
to place eQTLs in genomic context.

**Testing the set.** Rare variants are individually underpowered, so I used REGENIE's gene-based
burden tests, which collapse all qualifying rare variants in a gene into one burden score and ask
whether carrying *any* of them shifts disease risk. Four passes:

- **Omnibus** — all 40 genes in a single mask (ACAT-O full), giving one p-value for whether the set
  as a whole is associated with comorbidity.
- **Leave-one-out** — 40 further tests, each dropping one gene. A gene whose removal collapses the
  p-value or substantially shrinks the effect size is a driver of the set-level signal.
- **Directional** — the sign of BETA separates risk-increasing variants from protective ones.
- **Severity-stratified** — three masks (loss-of-function only, missense only, all qualifying
  variants) to identify which functional class actually carries the signal.

**Is the signal independent of known clinical risk?** Three nested models: base (age, sex, PCs
1–10), then adjusted for hypertension, then for hypertension, BMI, diabetes and smoking. Comparing
them separates a direct genetic effect from one routed through clinical factors — and
**hypertension came out as a mediator**. That is a more informative answer than a clean independent
signal would have been: it locates *where* the genetics acts rather than merely asserting that it
does.

**Antagonistic pleiotropy.** Separate burden tests on CHD-only and CKD-only phenotypes, comparing
the sign of BETA across them — opposite signs would mean the same variants protect one organ while
putting the other at risk, which is where a naive "risk gene" reading breaks down.

**Validation.** Significant associations cross-referenced against the GWAS Catalog and the eMERGE
Network, plus replication analysis and PheWeb (UK Biobank) to see what else the same variants
associate with.

**What the gene set points to.** Enrichment and network analysis converge on processes that both
organs depend on: **ciliogenesis** (primary cilia are required for cardiac outflow-tract
development and renal tubule formation), **extracellular-matrix remodelling** (collagen and elastin
integrity underpins both the vasculature and the glomerular filtration barrier), **metabolic
sensing via AMPK/mTOR** (cardiomyocyte survival and podocyte health), **NOTCH signalling**, cardiac
valve development, and the **TBX / GATA / PAX** transcription-factor families — a developmental and
structural story rather than a metabolic-risk-factor one.

---

### Protein–protein docking and conformational stability — MSc research, University of Manchester

The structural counterpart to the statistics: docking and conformational stability analysis in
HADDOCK, asking what implicated variants do physically — how they sit at an interaction interface,
and whether they destabilise a fold.

The pairing is the instinct that runs through the rest of my work: a statistical association tells
you *that* a variant matters; a structural model starts to tell you *how*, and gives you something
that can be wrong in an interesting way.

---

### [A Python proteome analysis pipeline](https://github.com/sahoo2000/proteome-analysis-pipeline)

Four standalone command-line tools taking a bacterial genome to ORFs, peptides, m/z values and
identification statistics — then ranking proteases by how well their peptides actually identify
the proteins they came from.

Built as proper Unix filters: stdin/stdout, meaningful exit codes, no interactive prompts, fully
pipeable and scriptable, with a deterministic demo genome so every number in the documentation
can be reproduced from a single command.

---

## 📐 Methods, and where I've used them

| Method | Applied to |
|---|---|
| Deep learning on raw sequencing signal (PyTorch) | Nanopore current traces → methylation calling and methyltransferase motif prediction |
| Bayesian inference — priors, posterior estimation, model comparison, uncertainty quantification | Model selection across competing biological hypotheses |
| Constraint-based / flux-balance dynamical modelling | Genome-scale metabolic system behaviour under defined conditions |
| Graph construction, network propagation, community detection, centrality | Genome–metabolite–environment interaction networks |
| Statistical genetics — gene-based rare-variant burden testing, omnibus and leave-one-out masks, severity stratification, mediation and pleiotropy analysis (REGENIE) | Shared architecture of congenital heart and chronic kidney disease |
| Enrichment and network analysis over curated gene–disease resources (DisGeNET, ClinGen, GeDiPNet, GTEx, GWAS Catalog, PheWeb) | Turning a 40-gene association set into pathway-level interpretation |
| Protein structure prediction and docking (AlphaFold, HADDOCK) | Enzyme structure, interaction interfaces, conformational stability |
| Genome assembly, binning and HMM-based pathway annotation | Sulfur-metabolism capacity across microbial communities |
| Dimensionality reduction (PCA, t-SNE, UMAP) | Single-cell embedding and cell-state geometry |
| Spatial statistics (Moran's I, neighbourhood enrichment, spatial hold-out) | Tissue architecture in AD cortex |
| Ensemble learning (gradient boosting, random/extra trees, voting) + SHAP / LIME | Interpretable spatial cell-type classification |
| Mixed-effects models, survival analysis, regularisation and cross-validation | Cohort and experimental-design analysis |
| Workflow orchestration — Nextflow and Snakemake, containerised with Docker/Singularity | Reproducible end-to-end pipelines over terabyte-scale sequencing datasets |
| HPC scheduling — SLURM job arrays, resource profiling, parallel and checkpointed execution | Assembly, binning, structure prediction and methylation calling at cluster scale |
| GPU-accelerated deep learning (CUDA, PyTorch) | Training neural networks on raw nanopore current traces; AlphaFold structure inference |

The through-line: **latent structure, dynamics, and inference under noise.** Nanopore traces are
continuous, high-rate and noisy; metabolic models are dynamical systems constrained by physics;
spatial transcriptomes are high-dimensional with real geometry. The modelling problems they pose
— recovering latent state, separating signal from measurement artifact, quantifying uncertainty —
are the ones I want to keep working on.

---

## 🧠 Why neuroscience

The nervous system is the case where the questions I already care about are hardest and most
interesting. It is a high-dimensional, noisy, dynamical system whose behaviour is not readable
off any single level of description — and where the gap between *a model that fits* and *a model
that explains* is at its widest.

That interest has been the constant across my work rather than a recent turn:

- **Formal coursework in neuroscience and neurobiology**
  - *Computational Neuroscience* — University of Washington: neural coding and decoding,
    biophysical and simplified neuron models, network dynamics, synaptic plasticity and learning
  - *Neuroscience and Neuroimaging* — Johns Hopkins University
  - *Fundamental Neuroscience for Neuroimaging* — Johns Hopkins University
  - *The Science of Mind and Decision Making* (Specialization) — University of Cambridge
  - *Understanding the Brain: The Neurobiology of Everyday Life* — University of Chicago

  The computational course covers the modelling side — how neurons encode, how networks behave
  dynamically, how synapses change. The neuroimaging courses cover the measurement side: what MRI
  and fMRI signals physically are, and what can and cannot be inferred from them. Between them
  they are the two halves I keep wanting to put together.
- **Neurodegeneration as a modelling problem** — my current work asks how the cellular
  architecture of the human cortex reorganises in Alzheimer's disease, and whether that
  reorganisation is spatially structured rather than diffuse. It is a question about
  *where* and *in what order* a system fails.
- **Gut–brain axis** (Research Assistant, 2020–21) — bidirectional signalling between the
  intestinal microbiota and the central nervous system, linking molecular mechanism to
  behavioural output through behavioural assays, network analysis and molecular docking.
- **Neuropharmacology** — authored a review on GPCR-targeted therapeutic strategies in
  neurodegenerative disease.
- **Undergraduate grounding** — animal physiology, human anatomy, biophysics, genetics, human
  genetics and gene therapy, developmental biology, immunology.

What I want next is the part I've had to approach from the outside: the theory of how neural
systems compute — dynamical models of circuits, coding and plasticity — applied with the same
insistence on validation I bring to biological data.

---

## 🧰 Toolkit

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![Scanpy](https://img.shields.io/badge/Scanpy-1a7f5a?style=flat&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

![Nextflow](https://img.shields.io/badge/Nextflow-0DC09D?style=flat&logo=nextflow&logoColor=white)
![Snakemake](https://img.shields.io/badge/Snakemake-039475?style=flat&logo=snakemake&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![SLURM](https://img.shields.io/badge/SLURM%20%2F%20HPC-2C3E50?style=flat)
![CUDA](https://img.shields.io/badge/CUDA%20%2F%20GPU-76B900?style=flat&logo=nvidia&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

---

## 🎓 Background

**MSc Bioinformatics and Systems Biology** — University of Manchester, **Distinction**
Computational Approaches to Biology · Bioinformatics · Programming Skills ·
Statistics and Experimental Design

**BSc (Hons) Biotechnology** — Amity University, Gold Medallist, CGPA 9.51/10, First Division
with Distinction

**Further training** — deep-learning courses and hands-on project work through edX, alongside the
computational-neuroscience coursework listed above.

Languages: English (fluent, degree taught in English) · French (four semesters)

---

## 🗣 Talks and posters

*Westernized diets exacerbate tumorigenesis by expanding H₂S-producing Desulfovibrio in murine
models of Atf6-driven colon cancer*

**Talks** — Seeon Conference (2025) · CRC 1371 Annual Retreat (2025)
**Posters** — Bioinformatics Conference, Freising (2024) · Food Processing & Health (2024) ·
CRC 1371 Annual Retreat (2023)

---

## 🤝 Get in touch

I'm always glad to talk about neural coding, dynamical models of biological systems, or what
happens when a model that fits beautifully turns out to be fitting an artifact.

[![Email](https://img.shields.io/badge/Email-jagadrupa.sahoo@gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:jagadrupa.sahoo@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-sahoo2000-181717?style=flat&logo=github&logoColor=white)](https://github.com/sahoo2000)

📍 Munich, Germany
