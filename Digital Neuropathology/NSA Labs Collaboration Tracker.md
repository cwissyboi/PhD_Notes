# NSA Labs Collaboration Tracker

Nov 24, 2026 · @Chris

## Background Information

## Current Solution

## NSA Solution

### Website stated benefits

Why choose NSA Labs (NeuroScience Associates)?

- A significant reduction in research and development times
- More reliable data acquisition through consistent sectioning and staining conditions
- Expedient turn around time – usually three to four weeks for up to 100 brains
- Competitive pricing customized to meet your needs
- Multiple configurations to suit various types of tissues and species
- A team of experienced histology professionals dedicated to your satisfaction

### MultiBrain

MultiBrain® embeds many specimens in one gelatin block, so they are all sectioned and stained together under the same conditions ([source](https://www.neuroscienceassociates.com/technologies/multibrain/)).

1. **Submission:** fixed brains are shipped to NSA, ideally overnight in Post Fixation Buffer.
2. **Embedding:** up to 40 specimens go into one gelatin block. The client sets each position with a Block Map Template. The gelatin encases the tissue without infiltrating it, so it does not affect staining.
3. **Sectioning:** the block is freeze-sectioned on a sliding microtome at 30–80 µm. Sections are collected in Antigen Preserve solution, which suits all stains and long-term storage.
4. **Resource of sections:** sections are spread over 24 cups in sequence, so each cup holds every 24th section and neighbouring cups hold adjacent serial sections.
5. **Staining:** selected cups get each stain. For mouse brains, for example, cups 1, 7, 13 and 19 get stain A. The remaining cups stay available for later stains.
6. **Return:** slides are ordered by anatomy, labelled and shipped. Unused sections can be stored at NSA for a fee, shipped to the client or returned.

- **Turnaround:** about 3–4 weeks from tissue receipt to slide shipment.
- **Stated benefits:** histology up to 40× faster, uniform section thickness and staining, easier comparison between cases, adjacent sections available for later stains, and built-in quality control because all cases share one slide.
- **For our project:** the page shows only rat and mouse examples and describes frozen sectioning of fixed tissue. FFPE and human tissue are not mentioned, so how MultiBrain applies to our FFPE MTL blocks needs to be confirmed with Robert.

### Large Format Technology

Large Format™ sections whole brains, including human hemispheres, in one continuous series, without cutting them into slabs or cubes, so the anatomy is never interrupted ([source](https://www.neuroscienceassociates.com/technologies/human-and-large-format-sectioning/)).

- **Method:** it builds on MultiBrain® principles.
- **Smaller brains** (monkey, sheep, pig, dog): typically cut at 40 µm and mounted on 2" x 3" slides.
- **Human hemispheres:** cut at 60–80 µm on a modified hydraulic microtome, with each section mounted intact on a single 3" x 5" slide.
- **Fixation advice:** keep the time from death to formaldehyde fixation short, perfuse-fix through the blood vessels when the brain is removed, and store the brain in 5–10 times its volume of buffered formaldehyde, changing it regularly.
- **Never freeze the tissue.** NSA says it can work with tissue in other conditions, but results are best when these guidelines are followed.
- **Stated benefits:** uniform staining and section thickness across the whole hemisphere. Intact, adjacent sections allow sampling that follows stereology principles. Neighbouring structures on the same slide give anatomical context, even when the study focuses on one small region.
- **For our project:** this would suit whole fixed hemispheres rather than our FFPE MTL blocks. The page does not mention FFPE, paraffin or frozen-then-fixed tissue, so it is unclear whether our fresh frozen hemispheres could be processed this way. This needs to be confirmed with Robert.

### Stainings

NSA does three types of staining: classic stains, its own specialty silver stains, and antibody staining (IHC, brightfield or fluorescent). Stains not on the list can be requested ([full list](https://www.neuroscienceassociates.com/technologies/staining/)).

Relevant for Alzheimer's and neuropathology in this project:

- **Aβ1-40 and Aβ1-42:** antibodies against the two main amyloid-β forms in plaques.
- **4G8 and 6E10:** broader amyloid-β antibodies, both already being considered for the pilot.
- **AT8:** phosphorylated tau (tangles and neuropil threads), the pilot tau stain.
- **Campbell-Switzer:** NSA's own silver stain, which shows amyloid plaques and tau abnormalities in one stain.
- **Congo Red and Thioflavine S:** dense, fibrillar amyloid plaques.
- **Iba1, CD68 and TMEM119:** microglia (Iba1 all microglia, CD68 activated microglia, TMEM119 brain-resident microglia).
- **GFAP:** astrocytes, which react around plaques.
- **TDP-43, alpha-synuclein and pSer129:** co-pathologies that often occur alongside Alzheimer's disease.

### Digital Imaging

NSA scans whole slides in brightfield. Fluorescence is imaged only manually ([source](https://www.neuroscienceassociates.com/technologies/imaging/digital-imaging/)).

- **Whole-slide scanning:** Huron TissueScope LE120, brightfield only, up to 30 slides per batch at 10×, 20× or 40×.
- **Fluorescence:** manual Nikon microscopes only, so there is no whole-slide fluorescent scanning.
- **Delivery:** portable hard drive or FTP download. File formats are not stated, so this needs to be checked for our ML pipeline.

### Image Analysis

NSA builds a custom analysis workflow for each study and colour-calibrates all images before analysis ([source](https://www.neuroscienceassociates.com/technologies/imaging/image-analysis/)). Two of its methods relate to Alzheimer's disease:

- **Plaque burden:** the share of tissue covered by plaques, measured by particle count and densitometry (stain darkness). It works well with the high-contrast Campbell-Switzer stain.
- **Plaque quantification:** a system that segments individual plaques and quantifies their size and shape.

Both are classical threshold-based methods. Tangle or tau quantification is not listed, which leaves room for our own ML-based analysis.

### Other Customer Information

- **Block layout:** the client fills in a block map saying where each tissue sits in the MultiBrain block, which also sets its position on the slides. The standard templates are for animal tissue, so the layout for our 12 MTLs would need to be agreed with Robert ([source](https://www.neuroscienceassociates.com/instructions/multibrain-layouts/)).
- **Turnaround:** typically 3–4 weeks, depending on the number of stains and sections.
- **Cost:** per section, roughly the same as standard paraffin processing with one section per slide. Pricing is custom ([source](https://www.neuroscienceassociates.com/aboutold/faq/)).

## Agreement with NSA Labs

Based on the email thread between Henne and Robert (7–24 November 2026).

### Pilot (agreed)

- About 12 medial temporal lobe (MTL) samples on one block. At least 12 MTLs per block is possible.
- Centenarian cases where quantitative analysis has already been done, so NSA's results can be checked against existing data.
- Robert asks for a range of pathology results and blocks with plenty of tissue remaining.
- FFPE tissue. Henne selects and ships the tissue, and NSA removes the paraffin.
- Shipping fixed human tissue needs no special paperwork, so standard channels are fine. FFPE needs no dry ice.
- No fees from NSA for the pilot and no approvals needed. NSA will provide a documented scope of work.
- NSA is ready to receive the tissue and start at any time.

### Stainings (agreed for the pilot)

- **Tau:** AT8, available at NSA (preferred source Thermo Scientific #MN1020B).
- **Amyloid:** NSA will trial all the suggested amyloid markers:
  - Aβ1-40/42/43 (IBL #18584): complete Aβ signal, may show more than 3D6, and needs no formic acid, so it is gentler on the tissue.
  - 6E10: complete Aβ signal.
  - 4G8: less complete signal than 6E10.
  - 3D6: NSA has a lot of experience with it but cannot buy it as a commercial company. A vial must be sent with the pilot tissue.
- The final antibody choice will be discussed with the neuropathologists.

**What these stains are.** Each name is an antibody: a protein that sticks to one small, specific stretch of a target protein (its epitope). A coloured or fluorescent label on the antibody then shows where the target is in the tissue. Amyloid-β (Aβ) is a short peptide, usually 40–43 amino acids long, cut out of a larger parent protein called APP. Aβ clumps into plaques. Different amyloid antibodies bind different parts of Aβ, so they can show slightly different sets of plaques. That is why the pilot trials several and compares them with 3D6, which the existing quantitative data appears to be based on.

| Antibody / marker | Category (pathology / cells) | Study | Target and where it binds | Pros | Cons |
| --- | --- | --- | --- | --- | --- |
| 3D6 | Amyloid-β plaques | Pilot | Aβ, very start of the peptide (residues 1–5) | Reference for the existing centenarian data, so results stay comparable. NSA has a lot of experience with it. | Not commercially available to NSA, so a vial must be shipped. Usually needs formic acid pre-treatment, which is harsh on tissue. |
| Aβ1-40/42/43 (IBL #18584) | Amyloid-β plaques | Pilot | Aβ, start of the peptide, so it detects all lengths (1-40, 1-42, 1-43). Rabbit antibody from the Japanese company IBL; 18584 is its catalogue number ([Alzforum](https://www.alzforum.org/antibodies/amyloid-beta-n-terminal)). | Complete Aβ signal, may show more than 3D6. No formic acid needed, so gentler on tissue. NSA's usual choice. | Results may differ slightly from 3D6, so comparison with existing data must be checked. |
| 6E10 | Amyloid-β plaques | Pilot | Aβ, first part of the peptide (residues 1–16) | Complete Aβ signal. Widely used, so easy to compare with the literature. | Also binds the parent protein APP, so it can stain some normal cells, not only plaques. |
| 4G8 | Amyloid-β plaques | Pilot | Aβ, middle of the peptide (residues 17–24) | Picks up Aβ forms that have lost their start, which N-terminal antibodies miss. Widely used. | Less complete plaque signal than 6E10. Also binds APP. |
| AT8 | Tau tangles | Pilot | Tau, phosphorylated at two sites (Ser202/Thr205) | Standard antibody for tau tangles and threads, used for Braak staging. Available at NSA. | Only shows tau phosphorylated at those sites. |
| Aβ40 and Aβ42 (specific) | Amyloid-β plaques (and vessel amyloid) | Possible full study | Aβ, end of the peptide, telling the 40 and 42 forms apart | Aβ42 is the stickier form that seeds plaques; Aβ40 builds up in blood vessel walls (amyloid angiopathy). Shows which form dominates. | Two separate stains instead of one. |
| TDP-43 | TDP-43 inclusions (co-pathology) | Possible full study | TDP-43 protein, usually its phosphorylated form | Shows LATE, a common co-pathology in the very old that also causes memory loss. Important for separating causes of decline. | Often needs a phospho-specific antibody to avoid staining normal TDP-43 in cell nuclei. |
| Alpha-synuclein (incl. pSer129) | Lewy bodies (co-pathology) | Possible full study | Alpha-synuclein, often phosphorylated at Ser129 (Robert's example image used pSer129) | Shows Lewy bodies (Lewy body disease), another common co-pathology. | Pathology can be sparse in the MTL, so it may need other regions. |
| TMEM106B | TMEM106B fibrils (ageing) | Possible full study | TMEM106B protein, which forms fibrils in aged brains | Genetic risk factor for brain ageing and resilience, relevant for centenarians. | Henne marked it "if possible"; staining protocols are still new. |
| P62 | Protein aggregates (general) | Possible full study | p62 (SQSTM1), a protein that tags cellular waste | Broad marker of protein aggregates of several kinds. Shows waste-clearance problems. | Not specific to one disease, so it needs other stains to interpret. |
| Iba1 | Microglia | Possible full study | All microglia (the brain's immune cells) | Standard microglia marker. Shows how many there are and their shape. | Does not separate resting from activated microglia on its own. |
| CD68 | Microglia (activated) | Possible full study | Lysosomes in activated microglia and macrophages | Shows microglia that are actively engulfing material, for example around plaques. | Also stains macrophages from the blood. |
| P2RY12 | Microglia (resting) | Possible full study | Brain-resident, resting (homeostatic) microglia | Signal drops when microglia activate, so combined with Iba1 it shows microglial state. | Interpreted by loss of signal, which is harder to quantify. |
| CX3CR1 | Microglia | Possible full study | Microglia receptor for a neuron signal (fractalkine) | Reflects communication between neurons and microglia. | Antibodies for human FFPE tissue may be less established. |
| CD11c | Microglia (disease-associated) | Possible full study | A subset of activated, disease-associated microglia | Marks microglia linked to plaques and protective responses. | Fewer positive cells, so counts may be small. |
| GFAP | Astrocytes | Possible full study | Astrocytes | Shows astrocyte activation (reactive astrocytes) around plaques and tangles. | Astrocytes are present everywhere, so activation must be judged from shape and intensity. |
| SNAP25 | Synapses | Possible full study | A synapse protein | Measures synapse density. Synapse loss tracks cognitive decline closely. | Diffuse signal, harder to quantify than discrete objects like plaques. |
| CD4 | T cells (helper) | Possible full study | Helper T cells, which coordinate the immune response by signalling to other immune cells (including microglia and CD8 T cells) | Shows whether the adaptive immune system is being directed into the brain, and could relate to the inflammatory state of microglia. | Very few cells in brain tissue, so counts are low. CD4 is also found at low levels on some microglia and macrophages. |
| CD8 | T cells (cytotoxic) | Possible full study | Cytotoxic (killer) T cells, which recognise and destroy infected or abnormal cells | Studies find more CD8 T cells in Alzheimer's brains, especially near plaques and tangles, and they may contribute to neuron damage. The more likely of the two to show a disease-related signal. | Very few cells in brain tissue, so counts are low and need large areas to measure reliably. |

All antibody details apart from IBL #18584 are general knowledge, not taken from a source.

### Main study (going forward)

- The pilot will be used to estimate the scope and cost of the larger study.
- If the pilot paraffin blocks are representative of the brain bank's paraffin blocks, Robert will use them to estimate the budget.
- Two tissue options: paraffin block remnants (FFPE) or frozen unfixed hemispheres (FF).
- Henne's wish list of further markers: TDP-43, alpha-synuclein, GFAP, P62, Iba1, CD68, P2RY12, CX3CR1, CD11c, TMEM106B (if possible), SNAP25, and possibly T cell markers (CD4, CD8).
- Paraffin removal at scale might be outsourced.
- Melissa Murray (Mayo Clinic) is to be involved for digital neuropathology, after the neuropathologists have been informed.

### Still to be agreed

**Chris **

- [ ] Set up the three-way meeting with Robert (US mornings, Amsterdam late afternoons).

* [ ] Ship the 12 pilot MTLs once Henne has selected them, with a 3D6 vial if 3D6 is used.
* [ ] Final amyloid antibody choice, with the neuropathologists.
* [ ] Main study:
  - [ ] FFPE or fresh frozen tissue (to decide with Robert).
  - [ ] Final marker panel, with the neuropathologists and Melissa.

**Robert**

- [ ] Documented scope of work for the pilot.
- [ ] Budget estimate for the main study, based on the pilot blocks.

## Questions for Robert Switzer

- [ ] MultiBrain is described as up to 40× faster than traditional histology. I assume the "up to" depends on the size of the tissue samples embedded and stained together. What sizes will our samples be, and what speed-up should we expect for them?
- [ ] How does NSA's plaque quantification work (segmentation, then size and shape measures), and what software do they use for this analysis?
- [ ] The emails say at least 12 MTLs fit on one block. What is the maximum number of MTL samples NSA could fit in one block? (Their website says up to 40, but that may not apply to every type of sample.)
- [ ] How does the number of stainings affect the cost of the full study? If we add many more stainings, does the cost rise substantially, and does it scale linearly per stain, or are there fixed costs (embedding, sectioning) so extra stains are cheaper? What kind of deal could be made for a larger panel?
- [ ] Deparaffinisation for the whole cohort (not the pilot): the notes say this might be outsourced. What approaches could we take for the entire cohort, who could do it, and what costs would be associated with each option?

## Questions for Henne

- [ ] Overview of the FFPE and fresh frozen material available for the whole cohort.
- [ ] Tissue size (cm²) for each brain region.
- [ ] Selection of the 12 pilot MTLs.
- [ ] Main study:
  - [ ] How many tissue samples should be included?
  - [ ] Which brain regions should the tissue come from? Only the MTL, as in the pilot, or other regions as well?

## Questions for Neuropathologists

- [ ] Stainings:
  - [ ] Alternatives to 3D6: NSA is a commercial company and cannot buy 3D6, so we would have to ship them a vial. Which stains do you see as good alternatives? Henne listed 6E10, 4G8 and Aβ1-40/42/43 (IBL #18584). What is your opinion on each, including whether it needs formic acid and any other issues we should consider? Or is mailing 3D6 the right way to go?
  - [ ] General feedback on the list of possible stainings: what should we focus on? Is anything missing? Are there caveats we should consider for each stain? Are some of them effectively duplicates of one another?
    - [ ] For the pilot.
    - [ ] For the full study.
  - [ ] For each staining, what can we evaluate in the pilot to check that NSA's results are accurate, and how should we validate them?
    - The current idea is to compare NSA's results with tissues we already have stainings and quantitative data for. How confident are we that the existing stainings are a reliable reference? If the two do not line up, does that mean NSA's result is wrong, or should we only expect them to be roughly similar?
    - Are there any other ways we could validate the results?
- [ ] Current tissues (question for the neuropathologists or Henne):
  - [ ] What do we currently have, and how did we get it? An overview of the tissue held per donor (regions, FFPE or fresh frozen, block sizes, tissue remaining)
    - [ ] Maybe also its fixation history (how long it was fixed, and whether methods changed over the years).
  - [ ] Which cases are best for the pilot 12? They should cover a variety of pathology, have plenty of tissue left, and already have quantitative data to compare against.
- [ ] Your role going forward: could you help with annotations, such as pathology scores on scans, so we can train custom models on our own datasets? More generally, what should the next steps be?
- [ ] Cost of the current (in-house, manual) process: roughly what does one staining cost here, including labour, equipment and materials? If exact costs are not known, what indication can you give of the time and effort needed? This gives a baseline to compare with NSA.

## Glossary

| Term | Definition |
| --- | --- |
| Antigen Preserve solution | NSA's storage solution for cut, free-floating brain sections. It keeps the antigens (the proteins that antibodies detect) intact, so sections can be stained later or stored long-term. It is made of phosphate-buffered saline (PBS), ethylene glycol and polyvinyl pyrrolidone (PVP), and sections are stored in it below 0 °C. Storing sections this way also avoids problems with stains that are sensitive to formalin ([source](https://www.neuroscienceassociates.com/reference/solutions/antigen-preserve-solution/)). |
| FFPE (formalin-fixed, paraffin-embedded) | The standard way to preserve tissue in pathology. The tissue is fixed in formalin, which cross-links proteins and stops decay, then dehydrated and embedded in a block of paraffin wax. The blocks keep for decades at room temperature and are easy to ship. The paraffin must be removed (deparaffinisation) before staining. The alternative is FF (fresh frozen) tissue, which better preserves RNA and some proteins but needs storage at -80 °C and shipping on dry ice. |
| Formalin | A solution of formaldehyde gas in water, usually used as 10% neutral buffered formalin (about 4% formaldehyde). It fixes tissue by cross-linking proteins, which stops decay and keeps cell structure in place. The cross-links can hide the sites that antibodies bind to, so FFPE tissue often needs antigen retrieval (heat or enzyme treatment) before immunohistochemistry. |
| Paraffin | A wax that is solid at room temperature and melts at about 56–60 °C. After formalin fixation and dehydration, melted paraffin soaks into the tissue and is set into a block. This makes the tissue firm enough to cut into thin sections (typically 4–10 µm) on a microtome. Because paraffin repels water, it has to be dissolved out (deparaffinisation, usually with xylene) before water-based stains or antibodies can reach the tissue. |
| Microtome | An instrument that cuts tissue into very thin, even slices (sections) with a sharp blade, advancing the block by a set thickness for each cut. A rotary microtome is typical for paraffin blocks (about 4–10 µm). A sliding microtome with a freezing stage cuts thicker sections from frozen or gelatin-embedded tissue (30–80 µm, as in NSA's MultiBrain). A cryostat is a microtome inside a freezer, used for fresh frozen tissue. |
| Post Fixation Buffer solution | A neutral salt-water solution that fixed tissue is kept in once fixation is finished. It is not a fixative itself. Leaving tissue in formalin for too long keeps building cross-links, which can hide the protein sites antibodies need to bind to. Moving the tissue into a buffer stops this and keeps it stable and hydrated for storage and shipping. NSA uses phosphate-buffered saline (PBS) at pH 7.2, which roughly matches the salt balance and acidity of the body, and says it is acceptable for all stains. Tissue goes into the buffer after 16–24 hours in fixative. For storage longer than three weeks, 0.01% sodium azide is added to prevent bacterial growth and the tissue is kept at 4 °C ([source](https://www.neuroscienceassociates.com/post-fixative-buffer-solutions/)). |
| Formic acid | A simple, strong-smelling acid (the one in ant stings). In neuropathology, sections are soaked in concentrated formic acid for a few minutes before amyloid staining. This unfolds the tightly packed amyloid fibrils so antibodies such as 3D6, 6E10 or 4G8 can reach their binding sites, giving a much stronger plaque signal. The downside is that it is harsh: it can damage the tissue, lift sections off the slide, or weaken other markers on the same section. This is why the Aβ1-40/42/43 antibody (IBL #18584), which does not need formic acid, is noted as gentler on the tissue. |
| Peptide | A short chain of amino acids linked together. Peptides and proteins are the same kind of molecule; the difference is mainly size. Peptides are short, roughly under 50 amino acids, and usually have a simple or flexible shape. Proteins are longer chains, often hundreds of amino acids, that fold into complex 3D structures. Amyloid-β, at about 40–43 amino acids, is a peptide. It is cut out of a much larger protein, APP (amyloid precursor protein), which is about 700 amino acids long. Peptides like amyloid-β can stick together and build up into plaques. |
| Residue | One amino acid within a peptide or protein chain. Residues are numbered from the start of the chain, so "residues 1–16" of amyloid-β means its first 16 amino acids. Residue numbers describe where an antibody binds: 3D6 binds residues 1–5, 6E10 binds residues 1–16 and 4G8 binds residues 17–24. Antibodies that bind different residues can pick up slightly different forms of amyloid-β. |
| Fibril | A very thin, thread-like fibre built from many copies of a protein or peptide stacked together. In Alzheimer's disease, amyloid-β peptides stack into long, stiff amyloid fibrils, and bundles of these form the dense core of plaques. Tau forms fibrils inside neurons, which make up tangles. Stains such as Thioflavin S and Congo Red detect this fibrillar structure specifically. |
| Lewy body disease | A group of brain disorders in which the protein alpha-synuclein clumps into deposits inside neurons, called Lewy bodies. It includes Parkinson's disease and dementia with Lewy bodies, the second most common degenerative dementia after Alzheimer's. Symptoms can include fluctuating attention, visual hallucinations, movement problems and acting out dreams during sleep. Many Alzheimer's brains also contain Lewy bodies, which is why alpha-synuclein is on Henne's list of stains. |
| Lysosome | A small sac inside a cell that acts as its recycling centre. It is full of enzymes that break down worn-out proteins, damaged cell parts and anything the cell has swallowed. In Alzheimer's disease, lysosomes often get clogged and pile up in swollen nerve endings around plaques (dystrophic neurites), which the marker LAMP1 detects. CD68 sits mainly in the lysosomes of microglia and macrophages. When microglia become active and start eating debris such as amyloid or dead cells, they build more lysosomes and CD68 staining gets stronger, so CD68 marks activated, debris-clearing microglia. Combined with Iba1, which stains all microglia, it shows how many microglia there are and how many are actively clearing material. |
| Astrocyte | A star-shaped support cell in the brain. Astrocytes supply neurons with energy (lactate made from blood glucose), cholesterol and antioxidants, control blood flow, clear excess neurotransmitters and help form the blood-brain barrier. Unlike microglia (the brain's immune cells), they are caretakers rather than defenders. In Alzheimer's disease they become reactive around plaques and increase GFAP, which is why GFAP staining is used to measure astrocyte activation. |
