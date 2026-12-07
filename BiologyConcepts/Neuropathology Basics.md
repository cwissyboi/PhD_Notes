# Neuropathology Basics

Nov 19, 2026 · @Chris

Alzheimer's disease is defined by two protein clumps in the brain, amyloid-β plaques and tau tangles, but how much of them someone has and how well they think are only loosely linked. This doc builds neuropathology up from zero; companion docs cover Genetics Basics and Proteomics, Ageing and Methods.

## 1. Dementia and Alzheimer's: the clinical picture

Dementia is the symptom picture; Alzheimer's disease is its most common cause, and its brain changes start 15–20 years before symptoms.

- **Dementia** is a syndrome: cognitive decline severe enough to impair daily life. It has several causes.
- **Alzheimer's disease** causes roughly 60–70% of cases. Vascular disease, Lewy body disease and frontotemporal degeneration are others; mixtures are common in old age.
- **Mild cognitive impairment (MCI)** is measurable decline without loss of independence; it often precedes dementia.
- **Late-onset Alzheimer's** (after about 65) is the common form, shaped by many genes including APOE. **Early-onset familial Alzheimer's** is rare, starts in the 40s or 50s, and is caused by single mutations in APP, PSEN1 or PSEN2.
- The long silent phase before symptoms is why early blood markers are valuable.

Cognition is measured with tests such as the MMSE (a 30-point screening test) and domain-specific tests for memory, attention, language and executive function. The 100-plus Study tests participants repeatedly, giving cognitive trajectories.

## 2. From brain to slide: how neuropathology works

Neuropathology is the study of disease in nervous-system tissue, mostly under a microscope; for dementia it is done after death on donated brains, the only direct view of what happened in someone's brain. Brain scans and blood markers are indirect estimates.

### Step by step

1. **Preserving the brain.** After death the brain is removed and fixed in formalin so it does not decay. The time from death to fixation (the post-mortem interval) affects tissue quality.
   - **What formalin is and why it is needed:** formalin is formaldehyde dissolved in water (usually about 4%). It forms chemical bridges between proteins, called cross-links, which lock the tissue's structure in place; without fixation, the tissue's own enzymes and bacteria would quickly break it down. The same cross-links can hide the sites antibodies bind, which is why immunohistochemistry needs an antigen retrieval step.
2. **Cutting.** The fixed brain is cut into blocks from standard regions, embedded in paraffin wax, and sliced into sections a few thousandths of a millimetre thin, so light shines through. Each goes on a glass slide.
3. **Staining.** Tissue is almost transparent, so it is stained to make structures visible (below).
4. **Reading.** The pathologist records which abnormal deposits are present, how dense they are, which regions they have reached, and whether neurons are lost. These observations become the stage scores in section 7.

### Stains

Common IHC antibodies: **AT8** for phosphorylated tau, and **4G8** or **6E10** for amyloid-β. Different antibodies see slightly different forms of a protein, so the choice affects your digital measures.

### Stains in more detail

Each stain makes one kind of structure visible by binding to a chemical property (DNA, myelin, β-sheet fibrils: the stiff threads in plaques and tangles, formed when many copies of a protein stack their flat, fan-like folds into one long column) or, with immunohistochemistry, to one specific protein. The choice decides what you can see and how well it can be quantified digitally. Times below are approximate hands-on plus incubation times per batch of slides, after the tissue is already cut.

**Common steps for any stain on paraffin sections:** remove the wax and rehydrate the section, apply the stain, dehydrate again, and seal it under a glass coverslip. Paraffin sections are typically 5–10 µm thick.

#### Classic chemical stains

| Stain | How it works | What it shows | Why useful | Approx. time |
| --- | --- | --- | --- | --- |
| H&E (haematoxylin and eosin) | Haematoxylin binds acidic DNA, so nuclei turn blue-purple; eosin binds proteins, so the rest turns pink | Overall structure, neuron loss, infarcts, Hirano bodies, granulovacuolar degeneration; tangles and plaque cores only faintly | The routine first look at every block | 30–60 min manual, minutes on an autostainer |
| Cresyl violet (Nissl stain) | Binds RNA in neuron cell bodies | Neurons and cortical layers | Counting neurons, judging neuron loss; also used as a counterstain | \~30 min |
| Luxol fast blue (often with cresyl violet) | Binds the fatty proteins of myelin | Myelin in blue | White-matter damage and loss | About a day (overnight at \~56–60 °C) |
| Silver stains | Silver ions bind certain structures and are reduced to black metallic silver; such structures are called argyrophilic | Black plaques, tangles, threads | Classic method for plaques and tangles; CERAD was defined with a modified Bielschowsky stain | Several hours; finicky and variable between batches |
| Congo red | Binds the stacked β-sheet structure of amyloid fibrils | Red under normal light; apple-green birefringence under polarised light | The definitive chemical test that a deposit is true amyloid; plaque cores and CAA | 30–60 min |
| Thioflavin S | Fluorescent dye that binds β-sheet fibrils | Dense-core plaques, tangles, CAA glowing under a fluorescence microscope | Sensitive for fibrillar deposits; misses most diffuse plaques; fades over time | \~30 min |

The main silver variants:

- **Bielschowsky:** shows both plaques and tangles. The traditional all-rounder.
- **Gallyas:** very sensitive for tau (tangles, threads, and tau in glial cells), but poor for plaques.
- **Campbell-Switzer:** shows plaques and tangles in different colours.
- **Bodian:** an older variant, mainly for axons and tangles.

#### 

**What an antibody is:** a Y-shaped protein made by the immune system. The tips of the Y fit one specific target, its antigen, like a key fits one lock. In the body, antibodies tag invaders such as viruses for destruction. In the lab, antibodies are made against a chosen protein, such as phosphorylated tau; in IHC the antibody finds and sticks to that protein in the tissue, and a colour reaction marks every spot where it bound.

#### Immunohistochemistry (IHC): how it works

1. **Antigen retrieval.** Formalin cross-links hide many target sites. Heating the section in a buffer, or for amyloid soaking it in formic acid, re-exposes them.
2. **Blocking.** Proteins are applied to stop antibodies sticking where they should not.
3. **Primary antibody.** An antibody that binds one protein, or one form of it (for example tau phosphorylated at specific sites), is applied. Often overnight at 4 °C by hand.
4. **Secondary antibody.** A second antibody that binds the first one and carries an enzyme (usually HRP).
5. **Colour reaction.** The enzyme turns a chemical called DAB into a brown precipitate exactly where the target is.
6. **Counterstain.** Haematoxylin colours all nuclei blue, giving context around the brown signal.

Timing: by hand about 1–2 days; on an automated stainer about 2–4 hours. **Immunofluorescence** replaces DAB with fluorescent labels, so several proteins can be shown on one slide (multiplexing).

Two cautions for quantification: DAB darkness is not proportional to the amount of protein, so digital measures usually use the percentage of area stained or object counts rather than intensity. Colour deconvolution is used to separate brown DAB from the blue counterstain.

#### 

**Lewy bodies** are round protein clumps inside neurons, made mostly of misfolded α-synuclein, a protein that normally helps synapses release their messages. They are the hallmark of Parkinson's disease, cause Lewy body dementia when widespread in the cortex, and often appear alongside Alzheimer pathology in very old brains.

#### Useful antibodies

| Target | Antibody | What it labels | Why useful |
| --- | --- | --- | --- |
| Tau | AT8 | Tau phosphorylated at Ser202/Thr205: pretangles, tangles, threads, neuritic plaques | The standard for Braak staging and tau burden |
| Tau | PHF-1 | Tau phosphorylated at Ser396/404, more mature tangles | Tangle maturity |
| Tau | AT100 | Tau phosphorylated at Thr212/Ser214, mostly aggregated tau | More specific for clumped tau |
| Tau | MC-1, Alz-50 | Misfolded tau shape | Early-stage tau |
| Tau | p-tau217 antibodies | Tau phosphorylated at Thr217 | Matches the strongest plasma marker |
| Tau | RD3, RD4 | 3-repeat or 4-repeat tau forms | Telling different tau diseases apart |
| Amyloid-β | 4G8 | Middle part of Aβ (about residues 17–24); also APP | Widely used for plaque burden and Thal phase |
| Amyloid-β | 6E10 | Start of Aβ (residues 1–16); also APP | Common alternative to 4G8 |
| Amyloid-β | Aβ40- or Aβ42-specific | One length of Aβ | Vessel amyloid is rich in Aβ40, plaques in Aβ42 |
| TDP-43 | Phospho-TDP-43 (pS409/410) | Abnormal TDP-43 | LATE and frontotemporal degeneration |
| α-synuclein | Phospho-S129 or 5G4 | Lewy bodies and neurites | Lewy body disease |
| Neurons | NeuN | Neuron nuclei | Neuron counts and loss |
| Astrocytes | GFAP | Astrocytes | Gliosis; links to plasma GFAP |
| Microglia | Iba1 | All microglia | Microglia numbers and shape |
| Microglia | CD68 | Phagocytic, activated microglia | The active immune response around plaques |
| Synapses | Synaptophysin, PSD-95 | Synapse proteins | Synapse loss, the best correlate of decline |
| Myelin | MBP | Myelin basic protein | White-matter integrity |

#### Choosing stains for digital work

- Silver stains are classic but vary between batches, which makes them harder to quantify reliably.
- IHC with AT8 for tau and 4G8 or 6E10 for amyloid is the current standard for staging and is the most practical basis for digital measures.
- Batch effects come from the antibody lot, antigen retrieval, DAB development time, section thickness, fixation time and the scanner. They need stain normalization and batch adjustment.

#### Example images

I could not place images directly in the doc; these open-access pages show example slides:

- [Tangle maturity across stains (Moloney et al. 2021)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8478697/): Bielschowsky, H&E, Congo red, thioflavin S, thiazin red, and ten tau antibodies including AT8 and PHF-1, all in the hippocampus.
- [Neuropathology of Alzheimer's Disease (review)](https://pmc.ncbi.nlm.nih.gov/articles/PMC2918894/): modified Bielschowsky stain showing neuritic plaques and tangles.
- [Alzheimer disease (review)](https://pubmed.ncbi.nlm.nih.gov/20831921): 4G8 diffuse plaques, an H&E cored plaque, and an AT8 tangle with neuropil threads.
- [The neuropathological diagnosis of Alzheimer's disease](https://link.springer.com/article/10.1186/s13024-019-0333-5): neuritic plaques with Bielschowsky and thioflavin S.
- [IHC in tissue archived for up to 78 years](https://pubmed.ncbi.nlm.nih.gov/41883682/): AT8, 4G8 and 5G4 staining in the hippocampus and entorhinal cortex.

## 3. Brain regions to know

Tau and amyloid each spread through the brain in a fixed order, so a handful of regions carry most of the story.

| Region | Where and what | Why it matters here |
| --- | --- | --- |
| Entorhinal cortex | Inner temporal lobe; the gateway into the memory system | First place tau tangles appear (Braak I–II) |
| Hippocampus | Seahorse-shaped memory centre beside it | Tau reaches it next; memory loss follows; site of hippocampal sclerosis |
| Amygdala | Emotion centre next to the hippocampus | Where TDP-43 (LATE) usually starts |
| Limbic system | Ring of regions around the hippocampus, linked to memory and emotion | Braak III–IV |
| Neocortex | Outer layers handling language, attention, reasoning | Where amyloid starts (Thal 1); where tau ends (Braak V–VI) |
| Brainstem and cerebellum | Deep structures controlling basic functions and movement | Amyloid reaches them last (Thal 5) |

## 4. Amyloid-β: from APP to plaques

Amyloid-β is a small protein fragment that everyone makes every day; it causes trouble when too much of the sticky form is made or it is cleared too slowly, so it clumps into plaques between neurons.

### Step 1: APP, the starting protein

Neurons carry a protein called **APP** (amyloid precursor protein), made from the APP gene on chromosome 21. It sits in the cell's outer membrane, partly outside the cell and partly inside, like a rope passing through a wall. Its normal job is not fully known; it seems to help with synapse formation, growth and repair. Somewhere along that rope, partly outside and partly within the membrane, sits the short stretch that becomes amyloid-β if it is cut out whole.

### Step 2: cutting APP, two routes

Cutting is normal maintenance. Cells routinely trim membrane proteins to switch them on, release signals or recycle them. Enzymes called secretases cut APP by one of two routes:

- **The harmless route (most APP).** α-secretase cuts straight through the middle of the amyloid-β stretch, so amyloid-β can never form.
- **The amyloid route.** β-secretase (BACE1) cuts just outside one end of the stretch, then γ-secretase cuts inside the membrane at the other end. The stretch comes out in one piece: that piece is amyloid-β.

Everyone makes some amyloid-β, even young healthy people, and it may have normal roles at synapses or in fighting microbes.

### Step 3: Aβ40 versus Aβ42

γ-secretase does not always cut at exactly the same spot, so amyloid-β comes in different lengths:

- **Aβ40** (40 amino acids): about 90% of the total; fairly soluble and not very sticky.
- **Aβ42** (two amino acids longer): those extra amino acids repel water, making it much stickier. It clumps far more easily and seeds clumps that others join.

The mix matters as much as the amount. In blood, the **Aβ42/40 ratio** drops as Aβ42 gets trapped in brain plaques and less reaches the blood.

The genetics confirms production matters. Early-onset familial Alzheimer's mutations in APP, or in presenilin 1 and 2 (parts of γ-secretase), push production toward more amyloid-β or more Aβ42. People with Down syndrome have three copies of chromosome 21, so extra APP, and almost all develop Alzheimer pathology by middle age. A rare protective APP variant found in Iceland makes APP harder for β-secretase to cut, and carriers have lower Alzheimer's risk.

### Step 4: clearance, taking out the rubbish

Think of amyloid-β as rubbish the brain makes daily; all is well while it is removed as fast as it is made. Four routes:

- **Shredding:** enzymes such as neprilysin and insulin-degrading enzyme cut it into harmless pieces.
- **Eating:** microglia (the brain's immune cells) swallow and digest it; astrocytes help.
- **Shipping out:** it is carried across the blood–brain barrier into blood, then removed by liver and kidneys.
- **Washing:** fluid flowing along blood vessels flushes waste out, the **glymphatic system**, most active in deep sleep. This is one reason poor sleep is linked to Alzheimer's.

APOE helps manage clearance, and the ε4 version does it worse, so ε4 carriers build plaques earlier. TREM2 and other risk genes act through microglia, the eating route. In common late-onset Alzheimer's the main problem seems to be slower clearance; in the rare early-onset form it is overproduction.

### Step 5: from molecules to plaques

1. **Single molecules:** freshly cut amyloid-β, soluble and fairly harmless.
2. **Oligomers:** small clusters, especially of Aβ42. Many researchers think these small soluble clusters are the most toxic stage: they disrupt synapses and can trigger tau problems.
3. **Protofibrils and fibrils:** short strings, then long stiff fibres in which the molecules stack in a regular β-sheet pattern, stable and hard to break down. "Amyloid" means any protein folded into this kind of fibre.
   - **β-sheet:** a common way a protein chain folds, with stretches of the chain lying side by side like a folded paper fan, held together by hydrogen bonds.
   - **Fibril:** a very thin, long fibre made of many copies of the same protein stacked together. In amyloid, the β-sheets of thousands of molecules stack into one column, making a stiff, stable thread that cells struggle to break down and that stains such as Congo red and thioflavin S bind to.
4. **Plaques:** fibres pile up between neurons with other debris, visible under the microscope.

| Plaque type | What it looks like | Significance |
| --- | --- | --- |
| Diffuse | Loose, cloudy deposit | Common in healthy old brains; weakly linked to symptoms |
| Dense-core (neuritic) | Tight core ringed by swollen, damaged nerve endings, often tau-filled; microglia and astrocytes cluster around | Linked to disease; counted by the CERAD score |

Amyloid also builds up in the walls of brain blood vessels: **cerebral amyloid angiopathy (CAA)**. It weakens vessels, can cause small bleeds, and is very common in the oldest old.

### Step 6: what amyloid does

- **Synapses suffer first:** oligomers weaken signalling and synapses get pruned, before neurons die.
- **Inflammation:** microglia and astrocytes surround plaques; the response helps at first but becomes chronic and harms neurons.
- **It switches on tau:** amyloid activates enzymes that add phosphates to tau and speeds tau's spread out of the entorhinal cortex (section 6).
- **Blood vessels:** amyloid in vessel walls reduces blood flow and adds vascular damage.

## 5. Tau: from microtubules to tangles

Tau normally holds the transport tracks inside neurons together; in Alzheimer's it carries too many phosphate tags, falls off the tracks, clumps into tangles and spreads from neuron to neuron, and where tau goes, function is lost.

### Step 1: what tau normally does

Tau is a protein made from the **MAPT** gene on chromosome 17, found mostly in neurons. Neurons have long fibres called axons, sometimes up to a metre long. Inside run **microtubules**, like railway tracks: motor proteins carry cargo along them (mitochondria, proteins, building materials) between the cell body and the far-away synapses. Tau binds the tracks and keeps them stable, like sleepers holding rails together.

### Step 2: phosphorylation, the adjustable grip

Cells regulate tau by attaching and removing phosphate groups. **Kinases** add them; **phosphatases** remove them. Tau has dozens of sites where phosphates can attach. A few phosphates loosen tau's grip; removing them tightens it again.

Why loosen at all? The tracks cannot be glued in place forever:

- **Growth and repair:** when an axon grows, branches or heals, the tracks must be taken apart and rebuilt. The developing brain has naturally highly phosphorylated tau.
- **Changing synapses:** learning means synapses strengthen, weaken or form, which needs local remodelling of the cell skeleton.
- **Traffic:** tau on the tracks can get in the way of motor proteins; loosening it lets cargo pass.

Hibernating animals show phosphorylation itself is not the problem: their tau becomes highly phosphorylated during hibernation and returns to normal on waking, without tangles.

### Step 3: when the switch gets stuck

In Alzheimer's the balance breaks: kinases become too active and phosphatases do not keep up. Tau ends up with far too many phosphates at many sites at once. This is **hyperphosphorylated tau**, or **p-tau**. It can no longer hold the tracks, and falls off. The neuron is hit twice:

- **The tracks fall apart.** Transport along the axon stalls, so synapses at the far end stop receiving mitochondria and supplies, and start to fail.
- **Loose tau turns toxic.** Free p-tau drifts into the cell body, misfolds and starts sticking to other tau.

### Step 4: from clumps to tangles

A normal tau molecule is floppy, its sticky parts mostly hidden. Misfolded tau exposes them, so molecules stick together in stages:

1. **Oligomers:** small soluble clusters of a few molecules, too small to see under a normal microscope. Many researchers think these are the most toxic stage, damaging synapses before any tangle appears.
2. **Filaments:** clusters line up into long fibres of two twisted strands, **paired helical filaments**. They are very stable and hard for the cell to break down.
3. **Tangles:** filaments pile up in the cell body as **neurofibrillary tangles**, the shapes AT8 staining shows.

Tau also collects in two other places. **Neuropil threads** are short tau-filled stretches in the neuron's thin branches (dendrites and axons); they can be a large share of total tau, which is why digital pathology measures more than tangles. And tau gathers in the damaged nerve endings around amyloid plaques, which makes a plaque "neuritic". When the neuron dies, the tangle can remain as a **ghost tangle**, a tombstone where the cell was.

### Step 5: how tau spreads

Misfolded tau does not stay in one neuron. Small clumps are released, cross the synapse and enter the connected neuron. There they act as a template, pushing healthy tau into the same misfolded shape, which recruits more, a chain reaction called **seeding** or **prion-like spread**. Because it follows the brain's wiring, it spreads in a predictable order (Braak stages, section 7):

- **Stages I–II:** entorhinal cortex. Usually no symptoms; many healthy older people are here.
- **Stages III–IV:** hippocampus and surrounding limbic areas. Memory problems often appear.
- **Stages V–VI:** neocortex. Language, attention and reasoning fail; dementia is usually clear.

That is why tau tracks symptoms much more closely than amyloid does.

## 6. How amyloid and tau work together

Amyloid appears to be the trigger and tau the executioner: amyloid builds up first, then drives tau out of the memory gateway into the rest of the brain, where it destroys function.

- **Amyloid first.** Amyloid often builds up 15–20 years before symptoms but on its own causes few.
- **Amyloid as accelerator.** Without amyloid, tau mostly stays in the entorhinal cortex. With amyloid present, tau spreads into the neocortex much faster.
- **Tau as the damage.** Tau burden matches neuron loss and symptoms far better than amyloid burden does.
- **Opposite directions of spread.** Amyloid starts in the neocortex and moves inward (Thal phases); tau starts deep in the entorhinal cortex and moves outward (Braak stages).

### The amyloid cascade hypothesis

The dominant model: amyloid build-up → tau spread → synapse loss and inflammation → neuron death → memory loss.

Evidence for: the familial mutations and Down syndrome (section 4) all raise amyloid, and antibody drugs that clear plaques, **lecanemab** and **donanemab**, modestly slow decline.

Caveats: the drug effect is small, and plaque amount matches symptoms poorly. Many older people, including many cognitively healthy centenarians, have plenty of plaques and still think clearly. So amyloid seems to set things in motion, while tau, inflammation and the brain's resilience decide how much damage follows.

## 7. Staging systems

Pathologists summarize Alzheimer pathology with coarse ordinal scores that track how far each lesion has spread or how dense it is; they suit diagnosis but blur subtle differences.

| Measure | What it scores | Scale |
| --- | --- | --- |
| Thal phase | How far amyloid plaques have spread: neocortex → hippocampal region → deep grey matter → brainstem → cerebellum | 0–5 |
| Braak stage | How far tau tangles have spread: entorhinal → limbic → neocortex | 0–VI |
| CERAD score | Density of neuritic plaques in the neocortex | None, sparse, moderate, frequent |
| NIA-AA ABC score | A = amyloid (from Thal), B = tau (from Braak), C = neuritic plaques (from CERAD), combined | Not, low, intermediate, high Alzheimer change |

The ABC score is the current official description of Alzheimer neuropathologic change. Because all of these are ordinal and coarse, WP1 replaces them with continuous digital measures (section 11).

## 8. Co-pathologies and look-alikes in the oldest old

Very old brains rarely show pure Alzheimer pathology; several other aggregates and vessel changes are common and also affect cognition.

| Pathology | What it is | Notes |
| --- | --- | --- |
| PART (primary age-related tauopathy) | Tangles in the memory regions with little or no amyloid | Very common in the oldest old; debated whether early Alzheimer's or a separate ageing process |
| ARTAG (ageing-related tau astrogliopathy) | Tau in astrocytes rather than neurons | Common with age; significance unclear |
| LATE (TDP-43) | Clumps of the protein TDP-43, starting in the amygdala and hippocampus | Strongly linked to memory loss in the very old; has its own stages |
| Lewy body disease | Clumps of α-synuclein (Lewy bodies) | Staged with a separate Braak scale; causes Parkinson's and Lewy body dementia |
| Cerebral amyloid angiopathy (CAA) | Amyloid in blood-vessel walls | Graded by severity; weakens vessels, small bleeds |
| Small vessel disease | Thickened small artery walls (arteriolosclerosis) and tiny strokes (microinfarcts) | Adds vascular damage |
| Hippocampal sclerosis | Severe neuron loss and scarring in the hippocampus | Often alongside LATE |

This is why your proposal speaks of "other age-related neuropathologies" alongside amyloid and tau.

## 9. The brain's response

Besides the aggregates themselves, pathologists look at how the brain reacts, and that reaction is closely tied to resilience.

- **Microglia**, the brain's immune cells, cluster around plaques and try to clear them. Several Alzheimer risk genes, such as TREM2, act through microglia.
- **Astrocytes**, the support cells, swell and form scars: **gliosis**. GFAP in blood reflects this activation.
- **Neuroinflammation**: the combined, long-lasting immune response, helpful at first and harmful when chronic.
- **Synapse loss**: loss of connections between neurons is what correlates best with cognitive decline.
- **Neuron loss**: the end stage, visible as thinning of regions such as the hippocampus.

## 10. Resistance, resilience and reserve

The gap between pathology and symptoms defines three groups, and cognitively healthy centenarians are rich in the first two.

| Concept | Definition | Example |
| --- | --- | --- |
| Resistance | Little pathology develops despite old age | A centenarian with almost no plaques or tangles |
| Resilience | Substantial pathology, but cognition is preserved | A centenarian with many plaques who still tests well |
| Vulnerability | Decline that matches or exceeds the pathology | Cognitive decline with moderate pathology |

Resilience is often linked to **cognitive reserve**: education, mentally demanding work and brain structure that let the brain cope with damage. Molecularly, resilience might come from better synapse maintenance, a calmer immune response or protective proteins. The 100-plus Study has shown that many cognitively healthy centenarians carry substantial Alzheimer pathology.

## 11. Digital neuropathology and brain proteomics

Digital neuropathology turns stained slides into continuous numbers per brain region, replacing coarse stages; this is where your ML background applies directly.

1. Brain sections are stained with antibodies against amyloid-β or p-tau, so lesions show up in colour.
2. Slides are scanned into **whole-slide images**: gigapixel files, often several gigabytes each.
3. Images are checked for blur, folds and staining differences, and stain-normalized.
4. Algorithms segment the lesions and compute measures per region: percentage of area covered, plaques per square millimetre, tangle and thread density.
5. Measures are harmonized across scanners, staining batches and time, then linked to other data.

Typical ML: tile the slide into patches, train a segmentation network (a U-Net, for example) or use a pathology foundation model, and aggregate. Labels are expensive, so weak supervision and multiple-instance learning are common.

**Coding analogy:** stain and scanner differences are a domain-shift problem, the same as batch effects in other data.

### Brain proteomics

For brain donors, the 100-plus Study also measures proteins directly in brain tissue, usually by mass spectrometry. Matching brain and plasma proteomes from the same person tests whether a blood signal reflects what is happening in the brain.

## 12. Practical factors and why it matters

Tissue handling and donor selection shape every measurement, so they belong in your models.

- **Post-mortem interval:** time from death to fixation affects tissue quality and protein measurements.
- **Fixation time:** how long tissue sat in formalin changes staining strength, which feeds straight into digital measures as a batch effect.
- **Selection bias:** brain donors are not a random sample of people.

> **Why it matters for BEACON-TOP.** WP1 builds continuous, harmonized pathology measures from 100-plus brain donors; WP3 links them to plasma proteins and cognition. The goal is to separate blood signatures of resistance, resilience and vulnerability, three biological stories that coarse stages blur together.

## Glossary and self-check

| Term | Meaning | Section |
| --- | --- | --- |
| ABC score | Official summary of Alzheimer change from Thal, Braak and CERAD | 7 |
| Amyloid-β (Aβ) | Fragment cut from APP that clumps into plaques between neurons | 4 |
| APP | Amyloid precursor protein, the membrane protein amyloid-β is cut from | 4 |
| AT8 | Standard antibody for detecting p-tau | 2 |
| Braak stage | 0–VI score of how far tau tangles have spread | 7 |
| CAA | Cerebral amyloid angiopathy, amyloid in vessel walls | 4, 8 |
| CERAD score | Density of neuritic plaques | 7 |
| Glymphatic system | Fluid flow that washes waste from the brain, mostly during sleep | 4 |
| Gliosis | Astrocyte swelling and scarring | 9 |
| IHC | Immunohistochemistry: antibody staining of one protein | 2 |
| LATE | TDP-43 pathology linked to memory loss in the very old | 8 |
| Microtubules | Transport tracks inside neurons that tau stabilises | 5 |
| Neuritic plaque | Dense-core plaque ringed by damaged nerve endings | 4 |
| Neuropil threads | Tau-filled stretches in thin neuron branches | 5 |
| Oligomers | Small soluble clusters of Aβ or tau, likely the most toxic form | 4, 5 |
| PART | Tangles with little or no amyloid, common in the oldest old | 8 |
| p-tau | Hyperphosphorylated tau | 5 |
| Resilience | Preserved cognition despite pathology | 10 |
| Resistance | Little pathology despite old age | 10 |
| Secretases | Enzymes that cut APP (α, β, γ) | 4 |
| Seeding | Misfolded protein templating misfolding in the next cell | 5 |
| Thal phase | 0–5 score of how far amyloid has spread | 7 |

### Self-check questions

1. Why is post-mortem neuropathology the only direct view of Alzheimer pathology? (2)
2. What are the two routes for cutting APP, and which one makes amyloid-β? (4)
3. Why is Aβ42 more dangerous than Aβ40, and why does the plasma Aβ42/40 ratio drop? (4)
4. Name the four clearance routes for amyloid-β and where APOE fits in. (4)
5. Why do neurons need to loosen tau's grip on microtubules at all? (5)
6. What two problems follow when tau becomes hyperphosphorylated? (5)
7. How does tau spread from region to region, and what does Braak staging track? (5, 7)
8. Why is amyloid called the trigger and tau the executioner? (6)
9. What is PART, and why does it matter for centenarian studies? (8)
10. Distinguish resistance from resilience with a centenarian example of each. (10)
11. Why are Braak and Thal stages limited for linking pathology to plasma proteins? (7, 11)
12. Name two tissue-handling factors that become batch effects in digital pathology. (12)
