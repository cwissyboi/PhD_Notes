# TO DO: Neuropathological scores to look into (Lorenz et al. 2025)

Dec 2, 2026 · @Chris

## Why these scores matter in the paper

Besides the four Alzheimer's scores (Thal Aβ phase, Braak NFT stage, CERAD NP score, ADNC), the neuropathologist scored seven more brain changes, numbered (5) to (11) in Section 2.8. Six of them were used as co-pathology adjustments in the plasma vs. neuropathology models: TDP-43 stage, Braak LB stage, atherosclerosis, atrophy, hippocampal sclerosis and infarcts. CAA stage was not an adjustment. It was analysed as an outcome (the last column of Figure 3).

The paper reports that these co-pathologies did not explain significant variance in plasma biomarker levels (Table S5, not in the PDF). Scoring details are in the Supplementary Methods and Figure S2, which I do not have yet.

## To do: the seven scores

Each item gives what the paper says (scale, the 60 brain donors' values from Table 2, the cited reference) and what to look into.

- [ ] (5) TDP-43 stage (0 to 3)
  - Paper: n = 59, median 0 (IQR 0 to 2), range 0 to 3. Used as an adjustment.
  - Look into: what TDP-43 is, what each stage means, and how it relates to LATE (which the paper names as a target for future plasma markers).
  - Note: the cited reference (36) is a plasma NfL trial paper, not a TDP-43 staging paper. Find the correct staging reference.
- [ ] (6) Hippocampal sclerosis (present or absent)
  - Paper: 14 yes, 46 no. Used as an adjustment.
  - Look into: what hippocampal sclerosis is, how it is judged under the microscope, and its link to TDP-43 and memory loss in the oldest old.
- [ ] (7) Braak Lewy body stage (0 to 6)
  - Paper: median 0 (IQR 0 to 1), range 0 to 5. Reference 37 (Braak et al. 2003, Parkinson's staging). Used as an adjustment.
  - Look into: what Lewy bodies are (alpha-synuclein), what the six stages mean, and why it is staged with a Parkinson's scheme.
- [ ] (8) Global macroscopic atrophy (0 to 3)
  - Paper: none 32, mild 22, moderate 6, severe 0. Used as an adjustment (called both "cortical" and "cerebral" atrophy in the paper).
  - Look into: how this is scored by eye at autopsy and what counts as mild, moderate or severe.
- [ ] (9) Cerebral atherosclerosis (0 to 3)
  - Paper: none 14, mild 25, moderate 21, severe 0. Used as an adjustment.
  - Look into: which brain arteries are assessed and how the grade is set.
- [ ] (10) Cerebral infarcts (present or absent)
  - Paper: 37 with infarcts, 23 without. Used as an adjustment.
  - Look into: what counts as an infarct here (large vs. micro-infarcts) and whether location or number was recorded.
- [ ] (11) Cerebral amyloid angiopathy (CAA) stage (0 to 3 in Methods)
  - Paper: median 1 (IQR 0 to 1), range 0 to 2. Reference 38 (Thal et al. 2003). Analysed as an outcome, not an adjustment.
  - Result: only the pTau-181/Aβ42 ratio was significantly linked to CAA stage (Figure 3). The discussion links this to Chong et al. (2021).
  - Look into: what CAA is (amyloid in vessel walls rather than plaques), what the Thal CAA stages mean, and why plasma markers might pick it up.

## Open questions about these scores

- [ ] CAA stage range: Methods say 0 to 3, Table 2 says 0 to 2. Is 0 to 2 just the observed range, or a typo?
- [ ] TDP-43 reference: reference 36 does not match the claim. Which staging scheme was actually used?
- [ ] Atrophy naming: is "cortical atrophy" (Results) the same variable as "cerebral atrophy" (Methods, Table 2, Figure 3)?
- [ ] Get the Supplementary Methods, Figure S2 and Table S5 for the scoring protocols and the co-pathology results.
- [ ] Ask Linda or Susan how these scores were handled in the models (for example, as ordinal or numeric covariates).
