# Genetics Basics

Nov 18, 2026 · @Chris

## How to use this guide

This doc covers the genetics behind your project, from DNA to genetic causal analysis (mainly WP5), built up so each section needs only the ones before it. Two companion docs cover the rest: **Neuropathology Basics** and **Proteomics, Ageing and Methods**.

| Part | Sections | What you get | Time |
| --- | --- | --- | --- |
| Foundations | 1–2 | DNA, genes, RNA, proteins, gene regulation | \~30 min |
| Variation and risk | 3–4 | SNPs, alleles, LD, GWAS, APOE, polygenic risk | \~45 min |
| Causality | 5 | pQTLs, colocalization, Mendelian randomization | \~30 min |

Each section ends with a box called **Why it matters for BEACON-TOP**, which ties the concept back to your proposal. Where an idea resembles something from machine learning or statistics, it is flagged as **ML analogy**. A running comparison of the genome to a codebase is flagged as Coding analogy. Numbers given are textbook approximations, not values to cite.

## 1. Cells, DNA and the genome

Every cell in your body carries a full copy of the same instruction set, the genome, written in DNA. Everything later in this guide is about how that instruction set is read, how it differs between people, and how its products change with age.

### The cell

The body has roughly 30 trillion cells of a few hundred types: neurons, liver cells, immune cells and so on. Most cells have a nucleus, a compartment that stores the DNA. Outside the nucleus sits the machinery that builds proteins and the mitochondria that produce energy.

Cells differ hugely in lifespan. Gut lining cells are replaced every few days. Most neurons are never replaced: the ones you have at 90 are largely the ones you had as a child. Keep this in mind for section 5.

### DNA: the molecule

DNA is a long chain built from four chemical letters, called bases: **A** (adenine), **C** (cytosine), **G** (guanine) and **T** (thymine). Two chains wind around each other as the famous double helix. The bases pair strictly, A with T and C with G, so each strand is the mirror of the other.

That pairing is what makes copying possible. Split the two strands, and each one is a template for rebuilding its partner. Errors in copying or damage to the letters are **mutations**.

### The genome: size and layout

- The human genome is about 3.1 billion base pairs long.
- It is cut into 23 chromosomes. Chromosomes 1–22 are the autosomes; the 23rd is the sex chromosome (X or Y).
- You have **two copies** of each autosome, one from each parent. So each cell holds about 6.2 billion letters in total.
- Mitochondria have their own tiny genome (about 16,500 letters), inherited from the mother only.

Positions in the genome are written as chromosome plus coordinate, for example chr19:44,908,684. Coordinates depend on which reference version is used (mainly GRCh37 or GRCh38), a classic source of bugs when merging datasets.

### Coding and non-coding DNA

- **Genome:** all of your DNA, about 3 billion letters per copy.
- **Exons:** the pieces of a gene that encode protein (section 2 explains how they are stitched together).
- **Exome:** all exons of all genes together, roughly 1–2% of the genome. Exome sequencing reads only this part; whole-genome sequencing reads everything.

Only about 1–2% of the genome directly encodes proteins. The rest is not junk: much of it controls when and where genes are switched on. Most disease-associated genetic variants sit in this regulatory DNA, not inside protein-coding parts.

**Coding analogy:** think of the genome as a 3-billion-character string over the alphabet {A, C, G, T}, stored in two slightly different copies per person. The protein-coding parts are the function bodies: the code that does the work. The regulatory DNA is the control logic around them: conditions and flags that decide when, where and how often each function runs. Much of the rest is closer to legacy code, copied along and rarely used.

> **Why it matters for BEACON-TOP.** "Genomic instability", one of the shared ageing processes in your proposal, means this DNA slowly accumulating damage and copying errors over a lifetime. Your genotype data (section 3) samples this string at selected positions, using the two-copy structure.

## 2. Genes, RNA and proteins

A gene is a stretch of DNA that the cell copies into RNA and then translates into a protein; proteins are what actually do the work. This flow, DNA → RNA → protein, is called the central dogma of molecular biology.

### Step by step

1. **Transcription.** In the nucleus, an enzyme copies one gene's DNA into a single-stranded working copy called messenger RNA (mRNA). RNA uses U (uracil) instead of T.
2. **Splicing.** Genes contain coding pieces (exons) interrupted by non-coding pieces (introns). The introns are cut out. Different combinations of exons can be kept, so one gene can make several protein versions (isoforms).
3. **Translation.** The mRNA leaves the nucleus. Ribosomes read it three letters at a time; each triplet (codon) specifies one of 20 amino acids. The result is a chain of amino acids.
   - A **codon** is a group of three mRNA letters that tells the ribosome which amino acid to add next, for example GCU means alanine.
   - With four letters in groups of three there are 64 possible codons for only 20 amino acids, so most amino acids have several codons. This is why a synonymous variant can change a letter without changing the protein.
   - One codon (AUG) also marks where to start, and three are **stop codons** (UAA, UAG, UGA) that code for no amino acid and end the protein chain.
   - **Amino acids are the Lego bricks of proteins.** An amino acid is a small molecule; there are 20 kinds, each with its own chemical properties (charged, water-loving, oily and so on). The DNA is read, codon by codon, into a chain of amino acids, usually a few hundred long. The order of the bricks decides how the chain folds, and the folded shape, together with the amino acids exposed on its surface, decides what the protein does. Humans have about 20,000 protein-coding genes, but the number of possible chains is astronomically larger.
4. **Folding.** The chain folds into a precise 3D shape. Shape determines function. Helper proteins (chaperones) assist folding.
5. **Modification and transport.** Proteins are often chemically tagged after they are made, for example with phosphate groups (phosphorylation) or sugars. Some stay in the cell, some sit in its membrane, some are secreted out of it, for example into the blood.
6. **Degradation.** Old or misfolded proteins are tagged and broken down, by the proteasome or by autophagy (the cell digesting its own components).

### What proteins do

The human genome has about 20,000 protein-coding genes. Their products include enzymes (speed up chemical reactions), hormones and signalling molecules (messages between cells), receptors (sense those messages), structural proteins (collagen, the cell skeleton), transporters, and antibodies (immune defence).

Proteins are named after their genes, with the human gene in italic capitals (*APOE*) and plain for the protein (APOE, or apolipoprotein E). You will see both forms in papers.

### Gene regulation: same code, different cells

A neuron and a liver cell carry identical DNA. They differ because they switch on different genes. Regulation happens at several levels:

- **Transcription factors:** proteins that bind DNA near a gene and turn it up or down.
- **Promoters:** the "start here" sign of a gene. In more detail: a stretch of DNA directly in front of the gene where transcription factors and the RNA-copying enzyme (RNA polymerase) attach, so transcription begins at the right spot. Promoters set a gene's baseline activity. Coding analogy: the function's entry point.
- **Enhancers:** volume knobs that turn a gene up. In more detail: short DNA stretches, sometimes hundreds of thousands of letters away from the gene, where transcription factors attach to boost that gene's activity. Different enhancers are active in different cell types, which is a big part of why a neuron and a liver cell use different genes. The DNA folds so the enhancer touches the promoter. Silencers work the same way but turn the gene down. Coding analogy: a remote flag saying "run this function more often". Variants in promoters or enhancers change how much protein is made, without changing the protein itself.
- **Epigenetics:** chemical marks on DNA (such as methylation) and its packaging that make genes easier or harder to read. These marks shift with age; DNA-methylation "clocks" are the best-known biological age measures before proteomic clocks.
- **RNA and protein stability:** how long the mRNA or the protein survives.

Because of all these layers, the amount of a gene's mRNA correlates only moderately with the amount of its protein. That is one reason to measure proteins directly.

### Proteostasis

Proteostasis (protein homeostasis) is the cell's balance of making, folding, and clearing proteins. When it fails, misfolded proteins clump into aggregates. Amyloid-β and tau in Alzheimer's disease (see Neuropathology Basics) are textbook examples.

**Coding analogy:** continuing section 1, transcribing a gene is calling one function, and the protein is its output. Gene regulation is the control logic deciding which functions run, how often, and in which cell type. Transcription factors make it recursive: they are the outputs of some functions and the conditions for others.

> **Why it matters for BEACON-TOP.** You measure the last layer, proteins, because they are closest to what actually happens in the body. Loss of proteostasis is one of the shared ageing processes in your proposal, and protein aggregation is the core of Alzheimer pathology.

## 3. Genetic variation

Any two people share about 99.9% of their DNA; the remaining 0.1%, a few million positions, explains part of why people differ in traits and disease risk. Genetics in your project means measuring those differences and relating them to proteins and outcomes.

### Kinds of variants

| Variant type | What changes | Example | Coding analogy |
| --- | --- | --- | --- |
| SNP (single-nucleotide polymorphism) | One letter | A G where most people have an A | Picture the genome as one long array. At the vast majority of indices, everyone holds the same value. A SNP is one of the few indices where the value commonly differs between people (e.g. rs429358). A gene such as APOE spans thousands of indices but contains only a handful of SNPs; an allele is a value that can sit there (A or G); your genotype is the pair of values across your two copies. Not to be confused with a genotyping array, the chip that reads pre-chosen indices. |
| Indel | A few letters inserted or deleted | Can shift the reading frame of a gene | Characters inserted or deleted, which can shift everything after them |
| Copy-number variant | A whole stretch duplicated or missing | Extra copies of a gene | A block of code duplicated or deleted |
| Structural variant | Large rearrangements | Inversions, translocations | Large sections moved, reversed or swapped between files |

Genotyping arrays mostly measure SNPs, so SNPs dominate what follows. Each known SNP has an ID like **rs429358**.

### Alleles, genotypes and frequency

- The versions at a position are **alleles**. Most SNPs have two: a common (major) and a less common (minor) allele.
- **Minor allele frequency (MAF)** is how common the minor allele is in a population. Common variants have MAF above about 5%; rare variants under 1%.
- Because you have two copies, your **genotype** at a SNP is one of three: 0, 1 or 2 copies of the minor allele (for example AA, AG, GG). Homozygous means the copies from your mother and your father carry the same allele (AA or GG). Heterozygous means they carry different alleles (AG).
- This 0/1/2 coding is how genotypes enter almost every statistical model.

APOE is a perfect worked example. APOE is a gene. Its three common versions (ε2, ε3, ε4) are its alleles, each defined by the combination of just two SNPs, rs429358 and rs7412. Your APOE genotype is the pair of alleles you carry, one from each parent, for example ε3/ε4.

### What a variant does

- **Missense:** changes one amino acid in the protein. Can alter its shape and function. The APOE SNPs are missense variants.
- **Synonymous:** changes a codon but not the amino acid. Usually harmless.
- **Loss-of-function:** breaks the protein (stop codon, frameshift).
- **Regulatory:** changes how much protein is made, not what the protein looks like. Most common disease-associated variants are of this kind.
  - **Where it sits:** in a gene's switch, such as a promoter or enhancer, not in the coding part.
  - **How it works:** transcription factors recognise short DNA "words" of about 6 to 12 letters. A SNP that changes one letter of such a word can make the factor bind more weakly, more strongly, or not at all.
  - **What follows:** the gene is switched on less or more often, so the cell makes less or more of the protein. The protein itself is identical.
  - **Typical effect:** usually modest, and often limited to one cell type, because an enhancer may only be active in, say, the liver.
  - **Link to your project:** a regulatory variant that shifts a protein's blood level is exactly what a pQTL detects (section 10).

**Coding analogy:** a missense variant is a bug inside a function body: the function still runs but does something slightly different. A regulatory variant is a bug in the control logic: the function is untouched, but it runs too often or too rarely.

### Germline versus somatic

**Germline** variants are inherited and present in every cell from conception: this is what genotyping measures. **Somatic** mutations are acquired during life in individual cells and passed only to their descendant cells. Cancer is fundamentally a disease of somatic mutations.

A bridge between ageing and cancer worth knowing: **clonal haematopoiesis**. With age, blood stem cells pick up somatic mutations, and some mutated clones expand. It raises the risk of blood cancers and is linked to cardiovascular disease and inflammation.

### How genotypes are measured

- **Genotyping arrays (SNP chips):** a cheap chip reads a few hundred thousand to a few million pre-chosen SNPs. This is what your cohorts most likely have.
- **Imputation:** the unmeasured SNPs are predicted statistically, using a reference panel of fully sequenced genomes. It works because of linkage disequilibrium (below). Imputed genotypes come as probabilities or "dosages" between 0 and 2, with a quality score.
- **Sequencing:** reads every letter (whole-genome) or all coding parts (whole-exome). Needed for rare variants; more expensive.

Standard genotype QC filters samples and SNPs on call rate (fraction successfully measured), MAF, and Hardy–Weinberg equilibrium (whether genotype counts fit the expected population ratios; strong deviations suggest errors).

### Linkage disequilibrium (LD) and haplotypes

DNA is passed down in chunks. When chromosomes are reshuffled between generations (recombination), nearby positions are rarely separated. So neighbouring variants are inherited together in blocks called **haplotypes**, and their genotypes are correlated. This correlation is **linkage disequilibrium**, often measured as r² between two SNPs.

Consequence: when a SNP is associated with a trait, all SNPs in LD with it show the association too. The associated SNP may just be a tag for the real causal variant nearby. Finding the causal one is called **fine-mapping**.

Fine-mapping usually narrows the signal to a few likely candidates rather than one proven SNP. Four approaches are combined:

- **Statistics:** the causal SNP should explain the whole signal; its neighbours only look associated because they are correlated with it. Tools such as SuSiE or FINEMAP give each SNP a probability of being causal and a small "credible set" that very likely contains it.
- **Different ancestries:** LD blocks differ between populations, so SNPs that always travel together in one population may be separated in another, breaking the tie.
- **Biological priors:** SNPs that change an amino acid, or sit in an enhancer active in the relevant tissue, get more weight. A synonymous SNP gets less, but is not ruled out.
- **Lab experiments:** edit each candidate (for example with CRISPR) and see which one actually changes gene activity.

**ML analogy:** LD is multicollinearity among features. Imputation is predicting missing features from correlated observed ones, using a training set (the reference panel).

### Ancestry and population structure

Allele frequencies and LD patterns differ between populations of different ancestry. If ancestry also correlates with the outcome, you get false associations (confounding). The standard fix is to compute principal components of the genotype matrix and include the top ones as covariates.

**ML analogy:** the top genotype principal components capture a latent confounder, just like batch in other omics.

> **Why it matters for BEACON-TOP.** WP5 uses genotypes from both cohorts. You will code them as 0/1/2 dosages, adjust for ancestry PCs, and use LD to interpret where signals come from. Close relatives in the 100-plus Study (centenarians and their offspring) also share genotypes, which matters for statistical independence (Proteomics, Ageing and Methods, section 5).

## 4. From variants to traits: GWAS, APOE and polygenic risk

A few variants have large effects on disease, but most risk comes from thousands of variants with tiny effects each; APOE is the big one for Alzheimer's, and polygenic risk scores add up the small ones. This section explains how those effects are found and combined.

### Heritability

In plain terms, heritability is the "nature" share in nature versus nurture: the percentage of the differences between people in a trait that comes from their genes. It describes a population, not one person, so 80% heritable height does not mean 80% of your height comes from genes.

Heritability is the share of variation in a trait, within a population, that is explained by genetic differences. Late-onset Alzheimer's is highly heritable (twin studies suggest roughly 60–80%). General lifespan is only modestly heritable. Extreme longevity, however, clusters strongly in families: siblings and children of centenarians live notably longer, which is the premise of the 100-plus offspring design.

### Genome-wide association studies (GWAS)

A GWAS tests millions of SNPs one by one for association with a trait, in many thousands of people.

- For each SNP, fit a regression: trait \~ genotype (0/1/2) + age + sex + ancestry PCs.
- Disease outcomes use logistic regression and report an **odds ratio** per allele; continuous traits (such as a protein level) use linear regression and report a **beta**.
  - **Odds ratio, explained:** odds are the chance something happens divided by the chance it doesn't (20% risk = odds of 20/80 = 0.25). The odds ratio compares two groups: if carriers have odds of 0.5 and non-carriers 0.25, the odds ratio is 2. Above 1 means higher risk, 1 means no effect, below 1 means protective. Per allele means each extra copy multiplies the odds by that number. For rare diseases it is roughly the same as "times the risk".
- Because about a million independent tests are done, the standard significance threshold is p < 5 × 10⁻⁸ (genome-wide significance). This is a Bonferroni correction, 0.05 divided by about a million effectively independent tests. Most GWAS papers use this fixed standard number rather than computing a false discovery rate with q-values: true hits are very sparse, and one strict shared bar keeps results comparable and false positives rare. At p < 0.01 you would expect about 10,000 false hits by chance.
- Results are plotted as a **Manhattan plot**: genomic position on the x-axis, −log10(p) on the y-axis. Associated regions appear as towers, because of LD.
- The published output, **summary statistics** (effect size, standard error and p-value per SNP), is what other analyses reuse: PRS, colocalization and Mendelian randomization all start from it.

**Adjusting for ancestry.** Suppose a GWAS pools Europeans and Native Americans, and Europeans happen to run more, which lowers their disease risk. Many SNPs are simply more common in Europeans for reasons unrelated to the disease. Those SNPs track "being European", which tracks running, so they falsely look protective. The problem is the different allele frequencies between groups (not mainly their LD patterns). The fix is to compute the top principal components of the genotype matrix, which capture each person's genetic background, and include them as covariates. Each SNP is then effectively compared among people of similar ancestry, removing these false signals.

GWAS findings are associations, not mechanisms. The tower tells you a region matters, not which gene or which variant.

### APOE in depth

APOE (apolipoprotein E) carries cholesterol and other fats between cells. In the brain it is the main transporter of cholesterol, mostly made by astrocytes and microglia. It also affects how amyloid-β clumps and is cleared, inflammation in the brain, and the integrity of blood vessels.

| Version | Approx. frequency (European ancestry) | Effect on Alzheimer's risk |
| --- | --- | --- |
| ε3 | \~75–80% of alleles | Reference (neutral) |
| ε4 | \~13–15% | One copy: roughly 3× risk; two copies: roughly 8–12×, with much earlier onset |
| ε2 | \~7–8% | Protective: lower risk than ε3 |

Recent work argues that carrying two ε4 copies is close to a distinct genetic form of Alzheimer's, because nearly all such carriers develop the pathology by old age. Cognitively healthy centenarians are depleted of ε4 and enriched for ε2 compared with the general population.

APOE also matters outside the brain. ε4 is linked to higher LDL cholesterol ("bad" cholesterol) and cardiovascular disease. Its relationships with cancer are mixed and are part of the cancer–neurodegeneration inverse-association literature cited in your proposal.

Practical point: because APOE is so strong, analyses are often run with and without APOE adjustment, and polygenic scores are built with and without the APOE region.

### Polygenic risk scores (PRS)

A PRS adds up a person's risk alleles, each weighted by its effect size from a large external GWAS:

```latex
\text{PRS}_i = \sum_{j=1}^{M} \beta_j \, g_{ij}
```

Here g is the genotype dosage (0 to 2) of person i at SNP j, and β is that SNP's effect size from the GWAS. Choosing which SNPs to include and shrinking their weights is a method choice: clumping and thresholding, or Bayesian shrinkage methods (PRS-CS, LDpred).

Limitations to remember:

- A PRS explains only part of the risk and works best at the extremes (top versus bottom few percent).
- It transfers poorly across ancestries, because LD and allele frequencies differ.
- It must not be built from a GWAS that included your own samples, or performance is inflated (data leakage).

**ML analogy:** a PRS is a pre-trained linear model whose weights come from someone else's huge dataset; you only apply it. Imperfect transfer across ancestries is a domain-shift problem.

### Longevity-associated variants

Beyond APOE, few variants reliably associate with extreme longevity; FOXO3 is the classic replicated example. Some protective variants in Alzheimer genes are enriched in centenarians. The Holstege group studies such variants directly in the 100-plus cohort.

> **Why it matters for BEACON-TOP.** WP5 integrates APOE genotype, polygenic risk scores and longevity-associated variants with protein trajectories. One concrete question: do APOE ε4 carriers show different plasma-protein trajectories before dementia, and do centenarians with risk genotypes show signs of compensation?

## 5. Genetics meets proteins: pQTLs, colocalization and Mendelian randomization

Genetic variants that change protein levels let you move from "this protein correlates with dementia" toward "this protein plausibly causes it", because genotypes are fixed at conception and cannot be caused by the disease. The three tools are pQTLs, colocalization and Mendelian randomization.

### Why correlation is not enough

A protein that is higher before dementia could be a cause, a consequence of early silent disease, or a marker of a shared third factor (such as kidney function or inflammation). Observational data alone cannot separate these. Genetics can, under assumptions.

### pQTLs

A **protein quantitative trait locus (pQTL)** is a genetic variant associated with the level of a protein. It is found by running a GWAS (section 4) with the protein level as the trait.

- **cis-pQTL:** the variant lies near the gene encoding that protein, conventionally within 1 megabase. The mechanism is usually direct: the variant changes how much of the protein is made, or its stability or secretion. cis-pQTLs are the most trustworthy.
- **trans-pQTL:** the variant lies elsewhere in the genome and acts indirectly, for example through a transcription factor or a receptor. Trans-pQTLs are more numerous but harder to interpret; some hubs affect many proteins at once.

**Coding analogy:** a cis-pQTL is an edit in the control logic right next to the protein's own function, changing how often it runs. A trans-pQTL is a change in some other function whose output feeds into that control logic.

Large pQTL maps already exist, from deCODE (Iceland, SomaScan), the UK Biobank Pharma Proteomics Project (Olink) and others. Your cohorts are small for discovery, so you will often use these external maps and test them in your data.

Remember the **epitope effect** in SomaScan (Proteomics, Ageing and Methods, section 3). A missense variant can change the protein's shape so the aptamer binds worse. The variant then appears to lower the protein level, but it only lowers the measurement. Checks: is the lead variant missense? Does the pQTL replicate on Olink, which uses antibodies binding elsewhere?

### Colocalization

Suppose a region holds a pQTL for protein X and also a GWAS signal for Alzheimer's. Because of LD (section 3), there are two possibilities:

- one shared causal variant drives both (interesting: X might mediate the disease effect), or
- two different causal variants sit close together and merely share an LD block (coincidence).

Colocalization methods, most commonly **coloc**, compare these hypotheses using the summary statistics of both GWAS across the region. They return posterior probabilities; the key one, PP.H4, is the probability of a single shared causal variant. A PP.H4 above about 0.8 is usually called colocalization.

### Mendelian randomization (MR)

At conception, each person receives a random half of each parent's alleles. A variant that raises protein X therefore acts like random assignment to slightly more X, for life, a natural randomized trial. If people genetically assigned more X also get more dementia, that supports X causing dementia.

&#91;embedded content: Mendelian randomization causal graph · 4 nodes, 3 assumptions\]

Solid arrows are the paths MR relies on; the red dashed lines are links that must not exist. The numbers match the three assumptions below.

The variant is an **instrumental variable**. It must satisfy three assumptions:

1. **Relevance:** the variant really affects the protein (a strong pQTL; an F-statistic above about 10 is the usual rule of thumb).
2. **Independence:** the variant is not linked to confounders of protein and disease (mostly holds because of random inheritance, given ancestry adjustment).
3. **Exclusion restriction:** the variant affects the disease *only* through the protein. A variant affecting the disease by other routes violates this; that is **horizontal pleiotropy**, the main threat.

The simplest estimate, for one variant, is the **Wald ratio**:

```latex
\hat{\beta}_{X \to Y} = \frac{\hat{\beta}_{G \to Y}}{\hat{\beta}_{G \to X}}
```

In words: the variant's effect on disease, divided by its effect on the protein. With several variants, the ratios are combined (inverse-variance weighted). Robustness methods such as MR-Egger and the weighted median test for pleiotropy.

**Two-sample MR** takes the variant–protein effect from one study (a pQTL map) and the variant–disease effect from another (a large Alzheimer GWAS). This makes MR possible without your own cohort having many cases, which is likely how it will be powered in your project.

A classic example: a variant in the IL-6 receptor gene (IL6R) mimics the effect of drugs blocking that receptor. MR with it predicted lower coronary heart disease risk, supporting IL-6 signalling as a drug target. cis-MR on proteins is now a standard way to prioritise drug targets.

### How the three fit together

1. Find or borrow a **pQTL** for a protein of interest.
2. Test **colocalization** with the disease GWAS signal in that region.
3. If they colocalize, estimate the causal effect with **MR**, and run sensitivity analyses.

Together they give "genetic support" for a protein, the phrase used throughout your proposal.

**ML analogy:** MR is instrumental-variable estimation from econometrics. Colocalization is model comparison between "one shared latent cause" and "two distinct causes" over correlated features.

> **Why it matters for BEACON-TOP.** WP5 uses pQTLs, colocalization and, where powered, MR to decide which plasma proteins linked to dementia or resilience are likely causal rather than bystanders. The proposal notes these will be used "where sufficiently powered", an honest flag that your sample sizes limit discovery.

## Glossary and self-check

### Glossary

| Term | Meaning | Section |
| --- | --- | --- |
| Allele | One version of a DNA position or gene | 3 |
| APOE ε2/ε3/ε4 | Lipid-transport gene; ε4 raises, ε2 lowers Alzheimer risk | 4 |
| cis- / trans-pQTL | Variant near / far from the protein's own gene that affects its level | 5 |
| Codon | Three mRNA letters coding for one amino acid | 2 |
| Colocalization | Test whether two genetic signals share one causal variant | 5 |
| Dosage | Number of copies (0–2) of a chosen allele | 3, 4 |
| Epitope effect | Variant changes protein shape, altering assay binding but not amount | 5 |
| Exome | All protein-coding parts (exons) of the genome | 1 |
| Germline / somatic | Inherited in all cells / acquired in some cells during life | 3 |
| GWAS | Test of millions of variants for association with a trait | 4 |
| Heritability | Share of trait variation explained by genetic differences | 4 |
| Imputation | Statistical prediction of unmeasured genotypes | 3 |
| LD | Correlation between nearby variants due to joint inheritance | 3 |
| MAF | Frequency of the less common allele | 3 |
| Mendelian randomization | Using genotypes as instruments to estimate causal effects | 5 |
| Odds ratio | Ratio of odds of disease between two groups | 4 |
| PRS | Weighted sum of risk alleles | 4 |
| Proteostasis | Balance of protein making, folding and clearance | 2 |
| SNP | Single-letter DNA position where people commonly differ | 3 |

### Self-check questions

Try to answer each in two or three sentences without looking. The section number is where the answer lives.

1. Why does a neuron behave differently from a liver cell if both carry the same DNA? (2)
2. Why do most disease-associated variants not change a protein's amino acid sequence? (2, 3)
3. A SNP has genotypes AA, AG and GG with G as the minor allele. How do you code them for a regression? (3)
4. Why does a GWAS hit usually appear as a tower of many SNPs rather than a single point? (3, 4)
5. Which two SNPs define the APOE types, and what is the risk pattern of ε2, ε3 and ε4? (3, 4)
6. Why is it wrong to evaluate a PRS on samples that were part of its training GWAS? (4)
7. A missense variant is a strong cis-pQTL on SomaScan but not on Olink. What might be going on? (5)
8. What does PP.H4 mean in colocalization? (5)
9. State the three instrumental-variable assumptions of MR, and which one pleiotropy breaks. (5)
