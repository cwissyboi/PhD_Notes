# Proteomics, Ageing and Methods

Nov 19, 2026 · @Chris

Your project measures about 8,000 plasma proteins, repeatedly per person, to find changes that come before dementia or cancer and signs of protection in centenarians. This doc covers the ageing biology, the blood measurements and the statistics; companion docs cover Genetics Basics and Neuropathology Basics.

## 1. The biology of ageing: shared roots, opposite fates

Ageing is the gradual build-up of molecular and cellular damage plus the body's weakening ability to repair it; cancer and neurodegeneration grow from the same damage but go in opposite directions. Your project's central hypothesis lives in this section.

### The hallmarks of ageing

A widely used framework (López-Otín and colleagues, updated in 2023) groups ageing into twelve hallmarks. The ones your proposal names are marked with ★.

| Hallmark | What it means in plain words |
| --- | --- |
| ★ Genomic instability | DNA is damaged thousands of times per cell per day, by copying errors, reactive oxygen from mitochondria, UV light and chemicals. Repair systems fix almost all of it, but they get less efficient with age, so somatic mutations and broken chromosomes slowly accumulate over decades. In dividing cells this can release growth brakes and lead to cancer; in neurons, which cannot be replaced, it causes stress, dysfunction and cell death. Impaired DNA repair is part of this hallmark |
| Telomere attrition | Telomeres are protective caps at chromosome ends: a short DNA sequence (TTAGGG) repeated thousands of times, like the plastic tip on a shoelace. They shorten with each cell division; when too short, the cell stops dividing (senescence) or dies. Most cancer cells switch on telomerase, an enzyme that rebuilds them, so they can keep dividing |
| Epigenetic alterations | Chemical marks on DNA (such as methyl groups) and on its packaging decide which genes are easy or hard to read. With age these marks drift: some genes that should be off switch on, others go quiet, and cells lose some of their identity. The drift is so regular that DNA-methylation "clocks" can estimate age from it. Coding analogy: the config files slowly getting corrupted |
| ★ Loss of proteostasis | Proteostasis is the balance of making, folding and clearing proteins. With age, chaperones (folding helpers) and the proteasome (the protein shredder) work less well, so misfolded proteins pile up and stick together into aggregates. Amyloid-β and tau in Alzheimer's are textbook examples, and long-lived neurons are especially vulnerable |
| Disabled autophagy | Autophagy ("self-eating") is how a cell wraps up worn-out parts, such as damaged mitochondria and protein clumps, and digests them for recycling. It slows with age, so junk accumulates. This overlaps with proteostasis, and boosting autophagy extends lifespan in animal studies |
| Deregulated nutrient sensing | Cells sense how much food is available through pathways such as insulin/IGF-1 and mTOR. Plenty of food says "grow and divide"; scarcity says "repair and conserve". With age these signals become mis-tuned toward growth. Turning them down (dietary restriction, the drug rapamycin) extends lifespan in many animals. Over-active growth signalling also feeds cancer |
| ★ Mitochondrial dysfunction | Mitochondria are the cell's power plants, turning food into usable energy (ATP). With age they produce less energy and leak more reactive oxygen molecules, which damage DNA, proteins and membranes. Neurons use enormous amounts of energy, so they are hit hard. Damaged mitochondria can also trigger inflammation |
| ★ Cellular senescence | When a cell is badly damaged (short telomeres, DNA damage, cancer-causing signals), it can permanently stop dividing instead of dying. That protects against cancer early in life. But senescent cells accumulate with age and secrete inflammatory and tissue-damaging proteins (the SASP), harming their neighbours. Many SASP proteins, such as GDF15, are measurable in plasma |
| Stem cell exhaustion | Stem cells are reserve cells that replace worn-out cells in tissues such as blood, gut, skin and muscle. With age they become fewer, slower or skewed toward certain cell types, so tissues heal and renew less well. In blood this links to clonal haematopoiesis (Genetics Basics, section 3). The adult brain has very few stem cells, which is why lost neurons are rarely replaced |
| Altered intercellular communication | Cells and organs constantly talk through hormones, growth factors and other circulating proteins. With age these messages change: some protective signals drop, harmful ones rise. Experiments joining the blood of young and old mice showed that blood factors can partly rejuvenate or age tissues, including the brain. This is the hallmark plasma proteomics sees most directly |
| ★ Chronic inflammation | With age, the immune system stays slightly switched on all the time, even without infection: "inflammaging". It is fed by senescent cells, damaged mitochondria, gut leakage and an ageing immune system. Inflammatory proteins such as IL-6 and CRP rise in blood and predict frailty, disease and death. In the brain, microglia drive neuroinflammation; in tissues, chronic inflammation can promote cancer |
| Dysbiosis | The gut hosts trillions of bacteria that help digest food, make vitamins and train the immune system. With age the mix becomes less diverse and shifts toward inflammation-promoting species, and the gut wall can become leakier, feeding inflammaging. Centenarians tend to have distinctive microbiomes. This is the newest and least settled hallmark |

The hallmarks interact. Damage triggers senescence; senescent cells secrete inflammatory factors (the SASP); inflammation damages neighbouring tissue. Many SASP and inflammatory proteins circulate in blood, which is why plasma proteomics can see ageing.

### Why ageing causes both cancer and neurodegeneration

|  | Cancer | Neurodegeneration |
| --- | --- | --- |
| Core problem | Cells survive and divide too much | Irreplaceable cells malfunction and die |
| Cell type involved | Mostly dividing cells (epithelium, blood) | Mostly non-dividing neurons |
| DNA damage leads to | Mutations that release growth brakes | Dysfunction, stress and cell death |
| Cell death programmes | Switched off | Over-active |
| Typical molecular theme | Proliferation, growth signalling | Protein aggregation, synapse loss, neuroinflammation |

**Coding analogy:** cancer-causing somatic mutations often break the control logic around cell division, like a loop whose exit condition was deleted. In neurodegeneration the code is largely intact, but the hardware running it, non-dividing neurons, wears out and cannot be swapped.

This opposition shows up epidemiologically as **inverse comorbidity**. People with Alzheimer's or Parkinson's disease get many cancers less often than expected, and vice versa. Several papers in your reference list (Catalá-López 2014, Sánchez-Valle 2017) document this. Proposed explanations include genes like p53 and PIN1, which push cells toward survival or death, being tuned one way or the other.

### Trade-offs: protection that costs later

Some processes protect against cancer early but drive ageing later. Senescence is the prime example: stopping damaged cells from dividing prevents tumours, but accumulated senescent cells cause inflammation and tissue decline. Evolution tolerates such trade-offs because their costs arrive after reproductive age (antagonistic pleiotropy).

Your proposal's phrase "molecular branch points" means exactly this: the point where shared age-related changes tip toward one fate or the other.

### Centenarians

Centenarians typically postpone major diseases into their last years, a pattern called compression of morbidity. Cognitively healthy centenarians have avoided or withstood both cancer and dementia for a century. That makes them a natural experiment in protection against both fates.

> **Why it matters for BEACON-TOP.** Your hypothesis is that cancer and neurodegeneration share early age-related processes and later diverge. The plasma proteome contains readouts of many hallmarks, especially inflammation, senescence and tissue damage, so it is a place to look for the shared start and the branch point.

## 2. Blood plasma and the circulating proteome

Blood plasma carries thousands of proteins released by every organ, so one blood draw is a mixed readout of the whole body's state. That makes plasma both powerful and messy.

### What plasma is

Blood is about 55% plasma (the liquid) and 45% cells: red cells, white cells and platelets. Spin blood in a tube with an anticoagulant (for example EDTA) and the cells sink; the liquid on top is **plasma**. If blood is allowed to clot first, the liquid is **serum**, which lacks clotting proteins. Plasma and serum are not interchangeable for proteomics.

### Where plasma proteins come from

| Source | Examples | What it tells you |
| --- | --- | --- |
| Classical plasma proteins, mostly from the liver | Albumin, clotting factors, complement | Liver function, nutrition, inflammation |
| Actively secreted signals | Hormones, growth factors, cytokines | How organs are communicating |
| Immune system | Antibodies, inflammatory proteins | Immune activation, inflammaging |
| Leakage from damaged or dying cells | Troponin (heart), neurofilament light (neurons) | Tissue injury |
| Senescent cells | SASP proteins such as GDF15 | Senescence burden |

The **dynamic range** is enormous. Albumin, about half of all plasma protein by mass, circulates at milligrams per millilitre. Many cytokines circulate at picograms per millilitre: about nine to ten orders of magnitude lower. Any measurement technology has to see both ends.

### Organ-enriched proteins

Atlases such as GTEx and the Human Protein Atlas show where each gene is expressed. Some proteins are made mainly in one organ: these are **organ-enriched**. Their plasma levels are then a proxy for that organ. This is the basis of organ-specific ageing clocks (section 4).

The brain is a special case. The **blood–brain barrier** tightly controls exchange between brain and blood, so brain-derived proteins are a small, diluted fraction of plasma. Yet some are now reliable clinical markers:

- **p-tau217** (phosphorylated tau): rises with Alzheimer pathology in the brain; currently the strongest single blood marker.
- **Amyloid-β 42/40 ratio:** drops as amyloid deposits in the brain.
- **NfL** (neurofilament light): released when neurons and their axons are damaged; not specific to Alzheimer's.
- **GFAP:** from astrocytes, the brain's support cells; rises with astrocyte activation.

These are the "Alzheimer-related plasma biomarkers" in your proposal. Neuropathology Basics explains the brain processes behind them.

### What else moves plasma proteins

Many non-disease factors shift protein levels. Some are major confounders:

- **Kidney function:** the kidneys filter small proteins, so lower kidney function (falling with age) raises hundreds of proteins at once. Kidney function, often as eGFR or creatinine, is a key covariate.
- **Age and sex:** thousands of proteins differ by both.
- **Body mass, smoking, medication** (statins, for instance), recent illness and inflammation.
- **Sampling factors:** fasting, time of day, and especially how long blood waited before processing and how it was stored (section 3).

**ML analogy:** plasma is a mixed signal of many sources plus confounders. Biologically informed features (organ-enriched sets, pathways) are a way to partly unmix it.

One historical note: the Wyss-Coray lab helped show, in mice, that factors in young blood can rejuvenate the old brain and vice versa. That work is part of why plasma is seen as active in ageing, not just a passive readout.

> **Why it matters for BEACON-TOP.** You infer the state of the brain and other organs from blood. Brain signals are faint and mixed with kidney, liver and immune signals, so covariate choice (age, sex, kidney function and more) drives whether findings are real.

## 3. Measuring proteins: how SomaScan works

SomaScan measures thousands of proteins at once by letting short, specially shaped DNA molecules (aptamers) grab their target proteins, then counting the captured aptamers. The output is a relative signal per aptamer, not a concentration, and its quirks shape every analysis you do.

### Aptamers

An aptamer is a short single strand of DNA that folds into a 3D shape able to bind one specific protein, much as an antibody does. SomaScan's aptamers are called **SOMAmers** (Slow Off-rate Modified Aptamers). Their DNA letters carry extra chemical groups that make them bind more tightly and specifically. Each aptamer is selected in the lab for its target from huge random libraries.

The 11K platform has roughly 11,000 aptamers. After removing controls, non-human targets and failed reagents, your data has 8,007 human-protein aptamers. Some proteins are measured by more than one aptamer, and they do not always agree.

### The assay in five steps

1. **Dilution.** Each plasma sample is split into several dilutions. Abundant proteins are measured in a highly diluted aliquot, rare ones in a concentrated aliquot. This handles the dynamic range from section 2.
2. **Binding.** Aptamers attached to beads are mixed with the sample and grab their targets.
3. **Washing and selection.** Unbound material is washed away. Steps exploiting the slow release of true binders remove weak, non-specific binding.
4. **Release.** The aptamers that held a protein are released. The protein itself is now discarded: the aptamer is the countable proxy.
5. **Read-out.** Released aptamers stick to complementary DNA spots on a microarray and light up. The brightness is reported in **relative fluorescence units (RFU)**.

### Normalization and QC

Raw RFU are adjusted in stages: correcting for array-level differences (hybridization normalization), plate-to-plate calibration, and scaling each sample's overall signal. The final step in the standard pipeline (adaptive normalization, ANML) scales samples toward a reference population. That step is debated: it can remove real biology when your samples differ systematically from the reference, such as centenarians. Know which normalization your dataset uses.

QC flags samples whose scaling factors fall outside accepted ranges. In your data, 2,674 of 2,698 samples pass.

RFU values are skewed and multiplicative, so analyses use log-transformed values. Effects are then interpreted as fold-changes.

### Known pitfalls

| Pitfall | What happens | What to do |
| --- | --- | --- |
| Relative, not absolute | RFU cannot be compared to clinical lab values or across platforms | Compare within the platform and cohort |
| Off-target binding | An aptamer partly binds a related protein | Check aptamer annotations; confirm key hits with another method |
| Epitope effects | A genetic variant changes the protein's shape so the aptamer binds worse, though the amount is unchanged | Be cautious with cis-pQTLs from missense variants (Genetics Basics, section 5) |
| Platform disagreement | SomaScan and Olink (antibody-based) correlate well for some proteins, poorly for others | Treat cross-platform replication as a strong test |
| Pre-analytical variation | Processing delay, freeze–thaw cycles and storage time alter some proteins | Model within-cohort; include storage time where possible |
| Plate and batch effects | Samples run on different plates or dates differ technically | Randomize, use bridging samples, adjust for plate |

### Pre-analytical variation in your data

Doetinchem samples were collected from the late 1980s onward and stored for up to decades. The 100-plus samples were collected and handled differently. The proposal notes that QC found **cohort-specific pre-analytical differences**. That is why the plan is to estimate effects within cohorts, within people and within families, and then combine results, rather than pool raw values across cohorts.

A specific trap in longitudinal data: in Doetinchem, older samples were stored longer. Storage time is then correlated with the person's age at sampling. If storage alters a protein, it can mimic or hide an ageing trend.

**ML analogy:** cohorts are different domains with a covariate shift. Within-domain effect estimation plus meta-analysis is safer than training on the pooled data.

> **Why it matters for BEACON-TOP.** Every result rests on aptamer signals. You need to know which normalization was used, which aptamers are reliable, which findings could be binding artefacts, and how storage time and cohort could fake a biological signal.

## 4. Biological age and proteomic clocks

A proteomic clock is a model that predicts age from protein levels; the gap between predicted and real age measures how fast someone is ageing, and it predicts disease and death. Your project builds on these clocks but aims beyond a single score.

### Chronological versus biological age

Chronological age is time since birth. Biological age is how old the body behaves. Two 70-year-olds can differ greatly in physical condition, cognition and remaining healthy years: that is Figure 1 of your proposal.

### How a clock is built

1. Take a training cohort with protein levels and known ages.
2. Fit a penalized regression (usually elastic net) predicting chronological age from the proteins. The penalty selects a sparse set, often a few hundred proteins.
3. Apply the model to new people to get **predicted age**.
4. Compute the **age gap**: predicted age minus real age. A positive gap means "older than your years".

Two technical traps:

- **Regression to the mean.** Predictions are pulled toward the average age, so young people tend to get positive gaps and old people negative ones. Always use the residual from regressing predicted on real age, or include age as a covariate.
- **The paradox of perfect prediction.** A clock that predicted age perfectly would carry no information beyond age. The useful signal is in the errors.

### Generations of clocks

| Kind | Trained to predict | Strength |
| --- | --- | --- |
| First-generation | Chronological age | Clean measure of age-related change |
| Second-generation | Mortality or health outcomes | Stronger prediction of disease and death |
| Organ-specific | Age, using only organ-enriched proteins | Separate age estimate per organ |

Key papers in your reference list:

- **Oh et al. 2023** (Wyss-Coray lab): organ clocks built from organ-enriched plasma proteins. People with an "older" heart were at higher risk of heart failure; an "older" brain predicted cognitive decline and Alzheimer's.
- **Argentieri et al. 2024**: a proteomic age clock in the UK Biobank (Olink platform) that predicted many chronic diseases and mortality.
- **Goeminne et al. 2025** and **Kivimäki et al. 2025**: further organ-specific clocks and their disease associations.

### Ageing is not a straight line

Earlier Wyss-Coray work (Lehallier 2019) found that plasma proteins change in waves, with peaks of change around ages 34, 60 and 78. Different proteins also change at different rates and in different directions. A single linear age score hides this.

### Cross-sectional versus longitudinal

Most clocks are trained on one sample per person, comparing different people of different ages. That mixes three things:

- true within-person ageing,
- cohort effects (people born in 1930 grew up differently from those born in 1970),
- survivor bias (the 90-year-olds in a study are those who did not die earlier).

Repeated samples from the same person, as in Doetinchem, separate the first from the other two. They also allow a **pace of ageing**: the slope of change within a person, rather than a single snapshot.

**ML analogy:** a clock is supervised learning on a proxy label (age) where the residual, not the prediction, is the product. Cross-sectional training is like learning dynamics from a single snapshot of many systems.

> **Why it matters for BEACON-TOP.** WP2 maps within-person protein trajectories over up to 40 years, which most clock studies cannot do. The proposal explicitly aims for a temporal map of which proteins diverge, when, and toward which disease, rather than one universal biological-age score.

## 5. Study design and statistics

Your data are unusual because they follow the same people over decades and include families built around exceptional longevity; the statistics must respect repeated measures, family relatedness, censoring and 8,000 simultaneous tests.

### The two cohorts

|  | Doetinchem Cohort Study | 100-plus Study |
| --- | --- | --- |
| Run by | RIVM (Monique Verschuren) | Amsterdam UMC (Henne Holstege) |
| Design | Population cohort, repeat visits about every 5 years since the late 1980s | Cognitively healthy centenarians, their children and the children's spouses |
| Samples in your data | 1,672 from \~364 people (\~4–5 each) | 1,026 from \~824 people |
| Strengths | Within-person trajectories over up to 40 years; registry-linked cancer, hospital and death outcomes | Extreme resilience; repeated cognition; neuropathology and brain proteomics for donors |
| Limitations | Modest size, so few dementia cases per subtype | Selected population; survivor bias; mostly one sample per person |

### Core vocabulary

- **Cross-sectional:** one measurement per person. **Longitudinal:** repeated measurements over time.
- **Prospective:** samples taken before the outcome happens. This guards against reverse causation (the disease changing the protein), but not completely, because pathology starts years before diagnosis.
- **Confounder:** a variable affecting both exposure and outcome (age, sex, kidney function, smoking, BMI).
- **Covariate adjustment:** including confounders in the model. Adjusting for something that lies on the causal path (a mediator) removes real signal; choose covariates deliberately.
- **Survivor bias:** centenarians are, by definition, those who survived. Anything that kills earlier is depleted among them.

### Mixed-effects models for trajectories

Repeated samples from one person are correlated. A linear mixed-effects model gives each person their own baseline and slope:

```latex
y_{it} = (\beta_0 + b_{0i}) + (\beta_1 + b_{1i})\,\text{age}_{it} + \boldsymbol{\gamma}^\top \mathbf{z}_{it} + \varepsilon_{it}
```

Here y is a protein level for person i at visit t. The β terms are population averages (fixed effects); b0 and b1 are person-specific deviations (random effects); z holds covariates such as sex, kidney function and storage time. Adding an interaction between age and future-disease status tests whether people who later develop dementia have different slopes.

Related ideas you will meet:

- **Splines** let trajectories bend, capturing nonlinear ageing (section 4).
- **Time to diagnosis** as the time axis: align everyone at their diagnosis date and look backwards, comparing with matched controls. This is how "detectable N years before onset" is estimated.
- **Families as random effects:** offspring of the same centenarian share genes and upbringing, so a family-level random intercept handles their correlation.

### Time-to-event (survival) models

For "who gets dementia, and when", the standard tool is the **Cox proportional hazards model**. It reports a **hazard ratio**: how much the instantaneous risk changes per unit of the predictor.

- **Censoring:** people who leave the study, or reach its end, without the event still contribute their event-free time.
- **Competing risks:** in old people, death often comes before dementia could be diagnosed. Treating death as simple censoring overestimates dementia risk. Use competing-risk methods (cause-specific hazards or Fine–Gray models).
- **Time-varying covariates:** protein levels measured at several visits can enter as values that update over time. Joint models link a trajectory model and a survival model.

### The offspring–partner design

Children of centenarians inherited half of a long-lived parent's genome. Their married-in partners share their household, diet, era and often social class, but not that genetic background. Comparing the two isolates the familial, largely genetic component of healthy ageing while controlling much of the environment. Your preliminary result, that offspring carry a lower mortality-risk proteome than their partners, uses exactly this design.

### High-dimensional analysis

- **Multiple testing:** with 8,000 proteins, 400 would pass p < 0.05 by chance alone. Control the **false discovery rate** (FDR), usually with Benjamini–Hochberg; report q-values.
- **Effect sizes and confidence intervals** over p-values, as the proposal emphasises.
- **Penalized regression** (lasso, elastic net) for multivariable signatures.
- **Cross-validation must be grouped by person and by family.** Repeated samples from the same person, or siblings, split across train and test folds leak information and inflate performance.
- **Stability analysis:** refit on resamples and keep features selected consistently.
- **Modules and pathways:** cluster correlated proteins into modules, and test whether hits are enriched for known biological pathways (Gene Ontology, Reactome). This turns protein lists into biology, and is how cancer and neurodegeneration results will be compared.

### Combining cohorts

Because of the pre-analytical differences (section 3), effects are estimated within each cohort and then combined:

- **Meta-analysis:** pool effect estimates weighted by precision; random-effects models allow true differences between cohorts.
- **Pathway comparison:** compare which pathways are hit, rather than individual raw levels.
- **Score transfer:** build a score in one cohort and test it in the other.

> **Why it matters for BEACON-TOP.** The proposal's methodological framework is this section: mixed-effects and time-to-event models, FDR control, penalized regression with grouped cross-validation and stability checks, and within-cohort estimation plus meta-analysis. Competing risk of death and survivor bias will be constant companions in the 100-plus data.

## 6. Putting it together: your work packages

Each work package draws on all three study docs; WP3 is your central package. Below, G = Genetics Basics, N = Neuropathology Basics, P = this doc, with section numbers.

| WP | Lead | What it does | Sections to know | Main pitfalls |
| --- | --- | --- | --- | --- |
| WP1 Data integration and quantitative neuropathology | You | Link plasma, genetics, cognition; digitize and harmonize pathology | P3, P5, N2, N7, N11 | Scanner and stain batch effects; mismatched IDs and timepoints |
| WP2 Longitudinal ageing trajectories | You | Within-person protein change over up to 40 years in Doetinchem | P1–P5 | Storage time confounded with age; nonlinear change |
| WP3 Plasma, cognition and brain pathology (core) | You | Proteins preceding dementia; signatures of resistance, resilience, vulnerability | P2–P5, N4–N10 | Few dementia cases; competing risk of death; survivor bias |
| WP4 Cancer–neurodegeneration divergence | Pegtel and Ali, with you | Compare pre-cancer and pre-dementia trajectories | P1, P4, P5 | Different case numbers per outcome; pathway-level comparison |
| WP5 Genetics and centenarian resilience | You | APOE, PRS, pQTLs, colocalization, MR | G3, G4, G5, P5 | Low power; epitope artefacts; pleiotropy |

### The four research questions, decoded

1. **When do trajectories diverge toward cancer or neurodegeneration, and how early are changes detectable?** Mixed-effects models on Doetinchem with time-to-diagnosis alignment (P4, P5).
2. **Which signatures reflect cognitive decline, pathology burden, resistance or resilience?** 100-plus plasma linked to digital pathology and cognition (N10, N11, P5).
3. **How do APOE, PRS and pQTLs shape trajectories?** Genotype-by-age interactions and genetic causal tools (G4, G5).
4. **Which pathways are shared, which are opposite, and how do centenarians buffer both?** Pathway-level comparison across disease directions, contrasted with centenarian and offspring profiles (P1, P5).

### Useful starting questions for your supervisors

- Which SomaScan normalization was applied (with or without ANML), and is unnormalized data available?
- How many incident dementia cases, and with which ascertainment, exist in the Doetinchem subset?
- Which pathology stains and regions are already scanned, and on which scanners?
- Which external pQTL maps and Alzheimer GWAS summary statistics does the group already use?

## Glossary and self-check

| Term | Meaning | Section |
| --- | --- | --- |
| Age gap | Predicted minus chronological age from a clock | 4 |
| Aptamer (SOMAmer) | Short folded DNA strand that binds one protein; SomaScan's probe | 3 |
| Censoring | Follow-up ending without the event | 5 |
| Competing risk | An event (often death) that prevents the event of interest | 5 |
| Dynamic range | Spread between the most and least abundant plasma proteins | 2 |
| FDR | Expected share of false positives among results called significant | 5 |
| Hazard ratio | Relative instantaneous risk from a Cox model | 5 |
| Inflammaging | Chronic low-grade inflammation with age | 1 |
| Mixed-effects model | Regression with person- or family-specific random effects | 5 |
| Organ clock | Age model using proteins enriched in one organ | 4 |
| Plasma | Blood's liquid part, with anticoagulant, cells removed | 2 |
| RFU | Relative fluorescence units, SomaScan's raw signal | 3 |
| SASP | Inflammatory proteins secreted by senescent cells | 1 |
| Senescence | Permanent arrest of cell division in damaged cells | 1 |
| Survivor bias | Distortion because only survivors are observed | 4, 5 |

### Self-check questions

1. Give one ageing process that may protect against cancer but promote neurodegeneration. (1)
2. Why can lower kidney function make hundreds of plasma proteins look "older"? (2)
3. Name two Alzheimer-related plasma biomarkers and what each reflects. (2)
4. What does an RFU value represent, and why is it not a concentration? (3)
5. How could storage time in Doetinchem mimic an ageing trend? (3)
6. Why is the age gap of a clock correlated with chronological age, and how do you fix it? (4)
7. What three things are mixed in a cross-sectional comparison of 50- and 90-year-olds? (4)
8. Why should cross-validation folds be split by person and by family? (5)
9. Why does ignoring death as a competing risk distort dementia estimates in very old people? (5)
10. What does the offspring–partner comparison control for, and what does it isolate? (5)
