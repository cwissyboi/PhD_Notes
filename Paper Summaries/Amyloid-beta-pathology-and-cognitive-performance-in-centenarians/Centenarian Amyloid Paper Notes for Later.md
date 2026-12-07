# Centenarian Amyloid Paper: Notes for Later

Dec 2, 2026 · @Chris

Paper: Rohde et al., "Amyloid-Beta Pathology and Cognitive Performance in Centenarians", *JAMA Neurology* 2025;82(8):837-847.

## Note 1: Brain regions and why they were selected

To do: look into the brain regions used in the paper and why they were chosen.

Regions in the paper (Methods, "Quantitative Aβ Load"):

- **Neocortex (4 regions):** middle frontal gyrus, inferior parietal lobe, temporal pole, occipital pole. All grey matter in each section was annotated as one region.
- **Medial temporal lobe (MTL):** one section at the level of the lateral geniculate nucleus, divided into:
  - 5 hippocampal subregions: dentate gyrus, CA4, CA3, CA2, CA1/subiculum
  - 3 parahippocampal subregions: presubiculum, entorhinal cortex, fusiform gyrus cortex

What the paper itself says about the choice: the main text does not explain why these regions were picked. It only says the frontal cortex was used for the no/low/high load cut-off (5.17%) because it was the most frequently and most severely affected region. More detail may be in Supplement 1 (eMethods, eFigure 1A, eFigure 2), which we do not have yet.

## Note 2: Thickness of the brain slices

To do: compare the slice thickness in this paper with what was discussed with Robert Switzer, and find out whether slices need to be this thin, or whether this was simply the thickness that was chosen.

Thickness in this paper:

- **Neocortical sections:** 8 µm
- **MTL section:** 6 µm

Other details from the same paragraph: formalin-fixed, paraffin-embedded tissue; stained for Aβ (6F/3D antibody, per the Limitations section); scanned at 20× on an Olympus VS200 slide scanner (software version 3.3); analysed in QuPath version 0.4.2 with a trained pixel classifier.

Open question: the main text does not say why 8 µm and 6 µm were used. The eMethods in Supplement 1 may say more.

## Note 3: Pixel classifier used to detect the plaques

To do: find out what type of pixel classifier they used to detect the Aβ deposits, and how it was trained.

What the paper says (Methods, "Quantitative Aβ Load"): only that a pixel classifier was trained in QuPath version 0.4.2 "to accurately detect different types of Aβ deposition with varying intensities". The details are in Supplement 1 (eFigures 1D through 1H and the eMethods), which we do not have yet.

The only citation here is reference 28: Bankhead P, et al. QuPath: Open source software for digital pathology image analysis. *Sci Rep*. 2017;7(1):16878. That paper is about QuPath itself, not this specific classifier.

## Note 4: Go through the results again, more critically

To do:

- Go through the Results section again, this time more critically.
- Really understand the different brain regions (the 4 neocortical regions and the 8 medial temporal lobe subregions), and how they relate to the results that were found. For example: why higher Aβ load in the neocortex and in CA1/subiculum, entorhinal cortex and CA3 went with lower executive functioning rather than memory, and why Aβ in CA3 marked centenarians with much more of every other pathology.

Related: Note 1 (why these brain regions were selected).

## Note 5: The three parahippocampal regions in more detail

To do: learn more about the three regions the paper calls parahippocampal (beside the hippocampus, as opposed to the 5 regions inside it).

Why they are relevant to this paper:

- **Entorhinal cortex (EC):** the gateway in and out of the hippocampus. The paper says it is affected at Thal phase 2 and was one of the two most frequently and severely affected MTL regions. Higher Aβ load here went with lower Digit Span backward scores. (General knowledge, not from the paper: it is also one of the first places tau tangles appear, Braak stages I and II.)
- **Fusiform gyrus:** on the underside of the temporal lobe. The paper says it is affected at Thal phase 2 and, with the EC, was the most frequently and severely affected MTL region. Figure 4 shows no significant links with test scores. (General knowledge: involved in recognising faces and objects.)
- **Presubiculum:** next to the subiculum, the exit end of the hippocampus. The paper places it at Thal phase 3, after the EC, fusiform gyrus and CA1/subiculum in how often and how heavily it was affected. Figure 4 shows no significant links with test scores. (General knowledge: contains head-direction cells, an inner compass.)

Related: Note 1 (why these regions were selected) and Note 4 (brain regions and results).

## Note 6: CAA type 2, amyloid drainage, and plasma proteomics

To do: do not forget this idea, and think about whether it could show up in the plasma proteomics.

What the paper found:

- Having **CAA type 2** (Aβ in the walls of larger blood vessels, sparing the capillaries; 17 centenarians) went with **better** memory and fluency: Visual Association Test, Rivermead delayed recall and Animal Fluency. This held even compared with the 21 centenarians with no CAA at all.
- CAA type 1 (capillaries involved; 34 centenarians) went with worse memory and executive functioning.
- The 5 resilient centenarians (high Aβ load but top 25% cognition) had more CAA type 2 than the 15 high-load centenarians who did poorly: 60% versus 7%.
- Unlike type 1, CAA type 2 did not correlate with the other neuropathology measures.
- Caution: this is an association, not proof of cause, and the groups are small.

The authors' explanation (Discussion): they do not think CAA type 2 is protective in itself. They speculate it may reflect Aβ being drained out of the brain through the blood vessels, because CAA increases after anti-amyloid immunotherapies.

My idea to follow up: if Aβ is being cleared out of the brain through the vessels, maybe this drainage could be visible in the plasma proteomics.
