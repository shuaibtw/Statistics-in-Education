# A2 Many Analysts: overview and action plan

*Written 19 Nov 2026 from the course notes (MATH10108 PDF, v. 2026-11-06), workshop-wk8.Rmd and the old SMARVUS codebook.*

## 1. What A2 asks for

**Task.** Write an analysis plan for a given research question, then carry it out on an existing dataset. Every group gets the same question and data, in the style of the "many analysts" projects in Ch. 4 (Silberzahn et al., 2018; Breznau et al., 2022).

- **Research question:** *What effect does statistics anxiety have on attainment?*
- **Dataset:** SMARVUS (Terry et al., 2023). 12,570 responses from 100 universities in 35 countries. Data on OSF (full CSV ≈ 68 MB, `https://osf.io/download/a4zmv/`).
- **Groups:** 4 people.

**Deliverable:** one `.Rmd` that knits to PDF (or to HTML that you print to PDF). It must have exactly three sections:

1. **Effect size summary.** One line: `d = A, 95% CI [B, C] based on N = D.`
2. **Summary of analysis approach.** At most 100 words: the type of analysis and the key choices (inclusions and exclusions).
3. **Details of the analysis.** The main body, written like the lecture notes: text, R code and its output mixed together. Write it for a classmate who knows statistics but hasn't seen the project. Explain the important features of the dataset and each choice you made. There's no page limit, but it "should be unlikely to need more than 6 pages".

**Timeline (from the notes):**
- Draft due **Mon 23 Nov, 12:00**. Week 10's workshop is peer review of drafts.
- Final due **Fri 4 Dec, 16:00**.

**Grading.** The University Common Marking Scheme. There is "no single correct answer" and no mark breakdown. The A-grade descriptors are:
- *Statistical analysis:* "sound and comprehensive", supports the conclusions, "free from all but minor errors".
- *Interpretation and critical discussion:* a clear overview, balanced interpretation, and conclusions that are clear and well-founded.

The descriptors for B and below show what to avoid:
- conclusions that are "weakly supported"
- "little or no nuances"
- "little acknowledgement of limitations or consideration of alternatives"
- "over- or under-interpretation"

## 2. Gaps and inconsistencies

1. **Weighting and deadlines are out of date in the notes.** The assessment table says 40% and "Monday of week 8", with a caution to check Learn. The Learn page isn't in the project. Confirm the 90% weighting and both deadlines on Learn.
2. **Submission route conflicts.** "Expected output" says upload the PDF to **Gradescope**. The timeline says final submission is **through Learn**. Check which applies to the draft and which to the final.
3. **The SMARVUS paper isn't in the project.** Terry et al. (2023), https://doi.org/10.5334/jopd.80. Its Sections 2.4–2.6 (demographics, measures, attention checks) are needed to justify the choices.
4. **The dataset isn't in the project**, and this workspace can't download from OSF or run R. Attach the CSV if you want me to run checks. Otherwise I'll write code for you to run.
5. **The codebook is an old version.** It covers SMARVUS_complete_250124, but the workshop uses smarvus_complete_050524. Download the current codebook (`https://osf.io/download/cruyz/`) and check that variable names (e.g. the `*_edited` grade columns) still match.
6. **Two different OSF links.** The notes link to osf.io/mhg94; the workshop links to osf.io/374vn. Use the same file version throughout and record it in the report.
7. **Not in the project:** the week 8 lecture (where `r_to_d` was demonstrated), workshop 9 materials, exemplars, and any A2-specific marking guidance.

## 3. Action plan

### Phase 0 — Set-up (Thu 19 to Fri 20 Nov)
- Agree the team charter using the workshop-wk8 prompts: meetings, file sharing (one shared Git repo or OneDrive folder for the single `.Rmd`), and how to handle problems.
- Confirm the Learn details (Gap 1–2). Download the full CSV and the current codebook. Everyone reads Terry et al. Sections 2.4–2.6.
- Finish the workshop-wk8 tasks on the Sussex subset. Use them as a **code validation check**. You should get:
  - 393 passing the amnesty check, 401 passing check 1 and 393 passing check 2
  - 375 after all checks
  - mean STARS score of 70.189
- Suggested split of work:
  - (A) grades and standardisation
  - (B) anxiety scales and reliability
  - (C) modelling and effect sizes
  - (D) write-up, figures and checking

### Phase 1 — Write the analysis plan *before* looking at the anxiety–grade result (by Sat 21 Nov)
Ch. 4.1.5 recommends this (pre-registration, transparency). Record each decision and its reason in the Rmd.

1. **Inclusion and exclusion**
   - Eligible respondents: undergraduates studying statistics (`eligibility_ug`, `eligibility_stats`).
   - Attention checks: decide between all six checks plus the amnesty check, or only the checks relevant to the scales you use. Report how many are lost at each step (a flow table).
   - Keep only respondents with a usable `grade`.
2. **Predictor**
   - STARS total, Q7.1_1–23 (drop the attention check Q7.1_24). Range 23–115.
   - Choose a rule for missing items, e.g. complete cases only, or a prorated mean if ≤ 2 items are missing.
   - Report Cronbach's α (reliability, Ch. 1.4.3).
   - Alternative measure: R-MARS-S (Q7.2_1–19 / –23) as a robustness check.
3. **Outcome (the hardest choice)**
   - Grades are on different scales: 0–100, 0–10, 0–20, reversed 5→1, and letters explained in `grade_category_notes`.
   - Options:
     - (a) **z-score grades within each module or university** (recommended primary). This puts every scale on one footing and removes differences in difficulty between universities.
     - (b) POMP rescaling, `(grade − low)/(high − low)`, with reversed scales flipped and letters mapped to the midpoint of their range.
   - Report how each university's grades were handled.
4. **Model.** Three reasonable options; pick one as primary and report the others as robustness checks:
   - (i) A pooled Pearson/Spearman correlation of STARS with standardised grade, converted with `effectsize::r_to_d` (Ch. 5.1.5). This ignores clustering.
   - (ii) A multilevel model, `lmer(z_grade ~ z_stars + (1 | university))`, then convert the standardised slope to d.
   - (iii) **A correlation for each university, pooled in a random-effects meta-analysis** (`metafor::rma`, forest plot, τ² and I²; Ch. 7). This handles clustering, shows heterogeneity, and uses week-7 methods directly. It is a strong candidate for the primary analysis.
5. **Covariates**
   - The primary estimate should be unadjusted: the total association.
   - The adjusted estimate is a sensitivity analysis, controlling for maths anxiety (R-MARS), test anxiety (R-TAS), prior maths level (`math_edu_level`), gender and year.
   - Explain that adjusting changes the question you are answering, and that controlling for a possible mediator is risky.
6. **Effect size and reporting**
   - State the sign convention: a negative d means higher anxiety goes with lower attainment.
   - Convert the CI as well as the point estimate.
   - N is the number of participants in the final analysis.
   - Keep the estimate's precision consistent with the CI.

### Phase 2 — Build the pipeline (Sat 21 to Sun 22 Nov)
- One cleaning chunk for each decision. Use inline R (`` `r ...` ``) for every reported number, never hard-coded values.
- Run sanity checks: grade distributions by university, STARS distribution, `table()` of excluded cases, and one scatterplot with a smooth line (check for non-linearity: Pearson vs Spearman, Ch. 3.1.1).
- Run the primary model and get the three-section summary line.

### Phase 3 — Draft and submit (Mon 23 Nov, 12:00)
- A complete draft beats a perfect half-draft, because the peer review in week 10 depends on it.

### Phase 4 — Robustness ("many analysts within one group") (24–30 Nov)
- Make a table and/or a dot-and-CI plot of d across reasonable specifications:
  - exclusion rule
  - STARS vs R-MARS-S
  - z-score vs POMP
  - pooled vs multilevel vs meta-analysis
  - unadjusted vs adjusted
- This is exactly what Ch. 4.1.5 recommends ("carry out a range of reasonable analyses and report them"), and it gives the "comprehensive" analysis the A descriptor asks for.

### Phase 5 — Interpretation and critical discussion (by 1 Dec)
- **Causal language.** The RQ says "effect", but the data are observational and cross-sectional (Ch. 1.2, 3.1). Say plainly that d describes an *association*. Name plausible confounders and reverse causation (weaker students may become more anxious).
- **Size of the effect.** Avoid Cohen's labels on their own. Use Kraft (2020) and Wiliam (2022) on what counts as an educationally meaningful size (Ch. 5.2.1).
- **Limitations:**
  - how comparable grades are across universities
  - self-selected samples
  - attention-check attrition
  - unreliable measures weakening the correlation (attenuation)
  - range restriction and differences between universities (Simpson, 2017)
  - the garden of forking paths, which your robustness table addresses
- **Balance.** Report how much the estimate depends on your choices, and what the heterogeneity (I²) means.

### Phase 6 — Revise and quality-check (2–4 Dec, submit before 16:00 Fri)
- Act on the peer-review feedback.
- Checklist:
  - [ ] Knits from a clean R session; the data source and file version are stated; `set.seed` is set where needed.
  - [ ] Exactly three sections. Section 1 matches the required format exactly.
  - [ ] Section 2 is ≤ 100 words (count them).
  - [ ] Every choice is justified; the exclusion flow adds up to N.
  - [ ] Figures have labels and units; no raw console dumps that nobody reads.
  - [ ] ≤ ~6 pages; code readable; no warnings or messages clutter (`message=FALSE`).
  - [ ] Sign and CI of d are consistent with the plots.
  - [ ] References for every method and claim used.

## Note on "100%"
Marks follow the Common Marking Scheme, so there is no checklist of marks to collect. Marks near 100 depend on the marker's judgement within the A1 band (90–100). The plan above targets every A-level descriptor directly.
