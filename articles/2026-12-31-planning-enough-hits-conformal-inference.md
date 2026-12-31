# Planning for Enough Hits: Conformal Inference Before the Screening Starts

A screening team has a practical question before it orders the next batch: how many candidates should it test to have adequate evidence that at least five will meet the success criterion? Counting hits after a run is easy. Planning a run around a desired number of hits is harder, especially when candidate outcomes have not yet been observed.

The paper *Conformal Inference on Success Counts: From Tests to Design* takes that planning problem seriously. Its abstract introduces two conformal procedures, A-Hit and B-Hit, for reasoning about the number of successes in a candidate sequence or batch. The key shift is from predicting each candidate in isolation to testing nested claims about a count: at least one hit, at least two, and so on.

This is a useful idea for experimental design, but it is not a magic hit counter. Its guarantees depend on assumptions, its inputs include labeled calibration data, and the abstract does not provide implementation details such as a particular score formula or tuning recipe. Let’s unpack what the paper says, what a careful workflow could do with it, and what a simple plotting tool can contribute without pretending to perform conformal inference.

## From candidate predictions to a count question

In a screening experiment, a hit is an outcome that meets a criterion set in advance. That criterion might be a measured response above a threshold or a binary assay result. The scientific team often needs several hits, not merely one promising candidate. It may therefore need to answer a design question before seeing the outcomes: how large a sequence or batch should be, or how many hits can it credibly claim are present?

The paper’s abstract frames this as inference on success counts. A prediction score and labeled calibration data inform tests of nested hypotheses about how many hits a sequence contains. “Nested” means the claims have an ordered structure. For example, the claim that a batch contains at least four hits implies that it contains at least three. Testing this family of claims supports a count-oriented answer rather than a list of isolated candidate predictions.

The abstract describes two procedures. **A-Hit** starts with a target number of hits and determines when to stop adding candidates to a sequence. Its output is the first sequence length at which the data provide sufficient evidence that the sequence has at least the target count. **B-Hit** starts with a fixed-size batch candidate sequence and reports the largest integer $c$ for which there is sufficient evidence that the batch has at least $c$ hits.

These are related but distinct planning questions. A-Hit asks, “How far must we go to support a target?” B-Hit asks, “For this fixed batch size, what count can we support?” Neither definition says that every candidate will be correctly classified, or that the reported count is the exact number of eventual successes. The abstract instead describes evidence about lower bounds on a count.

## What conformal inference contributes

Conformal inference uses a reference set of labeled calibration examples to construct prediction-based assessments. Here, the abstract says the procedures use prediction scores and labeled calibration data to test the nested count hypotheses. A notable computational point is that the authors construct conformal p-values without enumerating the possible locations of hits. That matters because a count hypothesis can correspond to many arrangements of successes and failures among candidates.

The stated guarantee is conditional on **exchangeability**: under this assumption, each procedure controls the probability of overstating the number of hits in finite samples. In plain language, the procedure is designed to avoid claiming a lower-bound count that is too high more often than the chosen nominal error level allows, when the exchangeability condition holds. The abstract also reports that empirical error rates stayed below nominal levels in simulations and that the authors illustrate both procedures in molecular screening.

Those claims should be read narrowly. The abstract does not give the simulation settings, numerical rates, score construction, calibration sample sizes, or details of the molecular-screening illustration. It does not establish that any particular dataset meets exchangeability, nor does it give a universal guarantee under distribution shift. The finite-sample claim depends on the stated assumption; it is not a blanket promise for arbitrary candidate streams.

## A practical data path, before any inference

A real workflow begins with a declared hit criterion and a well-defined candidate population. Keep candidate identifiers, measured outcomes when available, the binary hit label, and any prediction score used by the analysis. Calibration examples need labels. Split or otherwise define the calibration role before examining the target sequence, and record the sampling conditions that make exchangeability plausible. The abstract establishes the need for scores and labeled calibration data, but does not prescribe a file schema or preprocessing protocol.

Visualization can help inspect the inputs. A scatter plot may reveal a score-outcome relationship or suspicious ranges; a histogram can show score concentration or unusual tails. These are descriptive checks, not conformity tests and not evidence that exchangeability holds. Missing values, duplicated records, changing assay conditions, or a calibration set drawn from a different population can compromise the workflow even when a plot looks tidy.

### Dataset and product capability

**product_capability:** A modest capability could prepare screening records for review by exporting labeled scatter plots or histograms from a CSV file, while a separate, validated conformal analysis component handles count hypotheses. The visualization step helps scientists inspect score ranges and candidate measurements; it does not calculate A-Hit, B-Hit, conformal p-values, or hit-count guarantees. Keeping those responsibilities separate makes the boundary between exploratory graphics and formal inference visible.

**dataset_requirements:** Use a UTF-8 CSV with a header row and numeric columns for the selected score or measurement; a scatter plot also needs a numeric second column. For a research workflow, retain candidate ID, score, observed outcome, and hit label in a documented dataset, although this exact plotting utility only reads selected numeric columns. No particular public dataset is specified by the paper abstract. For any dataset chosen independently, inspect its current terms, availability, and schema before reuse.

**application_fit:** Screening scientists and statistical collaborators can use the plot as an initial data-quality and communication step: export a view, check ranges and omissions, then proceed to a separately specified count-inference analysis. The applied-dataset value is that score and outcome columns become inspectable artifacts alongside the labeled calibration records. A plot can expose obvious data problems, but it cannot certify the calibration design or establish exchangeability.

**mvp_scope:** Start with one local CSV, choose a numeric column for the horizontal axis and optionally a numeric vertical column, and export a labeled SVG or PNG. Use the histogram mode for one-variable distribution checks and scatter mode for two-variable inspection. Document excluded rows and preserve the source CSV. Do not add conformal calculations or claim screening guarantees: the smallest useful slice is visualization that supports, but is distinct from, formal analysis.

**feasibility_risks:** The utility requires a readable local CSV and Matplotlib, and it omits rows with missing or nonfinite selected values. It cannot validate scientific labels, resolve licensing restrictions, or determine whether calibration and target candidates are exchangeable. Dataset access and reuse terms must be checked individually. Large files may take longer to parse and plot, while dense scatter plots can become hard to interpret. Evaluation should check output readability, row counts, and data handling, not inferential validity.

## A worked example: inspect a tiny screening table

Suppose a team has six records from a pilot. The `score` is a model score, and `response` is a measured quantity. For this example only, the team has provisionally marked responses of at least 10 as hits. The rows are:

| candidate | score | response | hit? |
|---|---:|---:|---|
| A | 0.20 | 8 | no |
| B | 0.35 | 11 | yes |
| C | 0.50 | 9 | no |
| D | 0.65 | 13 | yes |
| E | 0.80 | 12 | yes |
| F | 0.95 | 7 | no |

There are six records and three provisional hits: B, D, and E. The hit fraction is $3/6=0.5$, or 50 percent. That is a checked descriptive calculation on this tiny table, not an estimate with a conformal guarantee and not a basis for claiming that a future batch will also have 50 percent hits.

Save the numeric columns as `measurements.csv` with headers `score,response`, then run the exact scatter command:

```bash
bash csv-visualize.sh --file measurements.csv --x score --y response --output scatter.svg
```

The plot provides a visual check of the six score-response pairs. The utility prints JSON reporting the output path, kind, number of included observations, and omitted rows. If all six rows contain finite numeric values, the expected counts are six observations and zero omitted rows. A second descriptive view can show the response distribution:

```bash
bash csv-visualize.sh --file measurements.csv --x response --kind histogram --title "Pilot responses" --output responses.svg
```

A histogram groups values into automatically selected bins, so it does not encode candidate identity. Neither plot computes a conformal p-value. A-Hit or B-Hit would require the method’s specified score and calibration procedure, which the abstract does not detail enough to reproduce here. The example is a workflow illustration, not a fabricated paper result.

## Assumptions and pitfalls worth checking

First, define the success criterion before analysis. Changing the threshold after looking at outcomes changes what counts as a hit and can make a planned interpretation misleading. Second, inspect how calibration examples were collected. Exchangeability is the abstract’s stated condition for finite-sample control; practical departures such as time trends, changed instruments, or a new candidate population deserve scrutiny.

Third, separate predictions from labels. Calibration data are labeled, but candidate outcomes in a prospective design are not yet observed. Do not silently use future outcomes as if they were available at planning time. Fourth, avoid reading a supported lower bound as an exact count. The abstract says B-Hit returns the largest supported integer, and the guarantee concerns overstatement of the number of hits, not certainty about every individual outcome.

Finally, plots are not validation certificates. A visually smooth score-response pattern cannot prove exchangeability, and a histogram cannot show that a calibration set is representative. Use graphics to notice and communicate data features, then document the assumptions behind the actual statistical procedure.

## Exercises with short answers

1. A team has a target of four hits and wants to decide how many candidates to add. Which procedure in the abstract matches that question? **Answer:** A-Hit, which reports the first sequence length supporting at least the target count.

2. A team has already fixed a batch size and wants the largest supported hit count. Which procedure fits? **Answer:** B-Hit.

3. Your CSV has 20 rows, but two selected values are blank and one is `inf`. What should the exact utility report if these are the only problematic rows? **Answer:** 17 observations and 3 omitted rows, assuming all other selected values parse as finite numbers.

4. A scatter plot looks orderly. Does that establish the paper’s exchangeability assumption? **Answer:** No. It is a descriptive graphic and cannot certify the sampling condition.

## Reference

“Conformal Inference on Success Counts: From Tests to Design.” arXiv:2612.48501. [https://arxiv.org/abs/2612.48501](https://arxiv.org/abs/2612.48501).

---

Published 2026-12-31.

**Source:** [arXiv:2612.48501](https://arxiv.org/abs/2612.48501): *Conformal Inference on Success Counts: From Tests to Design* by Yechen Fang, Rayane Laabid, Christine Shen, Hui Zou, Sean Xiang Yu, Archer Yi Yang (2026-12-30T14:06:57Z). Primary category: stat.ME. License metadata was not supplied.

This is an original explanatory note and product translation. Only public metadata and the abstract were used as research input; the paper is not redistributed.
