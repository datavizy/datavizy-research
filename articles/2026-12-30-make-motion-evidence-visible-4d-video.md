# Make Motion Evidence Visible: Connecting Video Questions to 4D Change

A video shows a person walking across a room. Ask a vision-language model (VLM), “Did the person move left or did the camera move right?” and a plausible-sounding answer is not the same as a well-grounded one. The question depends on change across frames, on which object the words refer to, and on how the camera itself moves. A single still image cannot settle it.

The paper **“Grounding Video Understanding in 4D Motion Evidence”** takes aim at this problem. Its central idea is to give a VLM explicit, object-related motion observations to reason from, instead of asking it to infer all motion from video appearance alone. That idea is useful to understand even if you never build a video model: it shows how carefully organized measurements can connect data to language, and how a plot can help people inspect those measurements.

## Why motion needs more than a sequence of pictures

A video is a sequence of images, but motion is a relation among observations over time. If an object appears at different image locations in successive frames, that difference may reflect the object moving, the camera moving, or both. Objects can also be occluded, change appearance, or be confused with nearby objects. Meanwhile, a question may refer to one particular person or event among many.

This makes motion understanding a data association problem as well as a visual recognition problem. The system needs to connect a phrase in a question to a relevant object, follow that object across frames, and summarize what changed. A raw collection of pixels contains clues, but those clues are not automatically organized into evidence that supports a particular answer.

The abstract describes a **training-free framework** built around a frozen 4D perception model. “Training-free” here characterizes the proposed framework as described by the authors. It does not mean that the perception model itself was never trained. The abstract says the framework uses query grounding to localize relevant objects over time, then initializes point tracking from those objects to establish correspondences across frames. Those correspondences support measurements of object motion and changes in motion. The framework also incorporates camera motion and organizes the observations as query-grounded motion evidence for a VLM.

## From a question to motion evidence

The approach can be read as a chain of linked tasks:

1. **Ground the query.** Use the question to identify the objects or events that matter, and localize the relevant objects over time.
2. **Track corresponding points.** Initialize point tracking from the objects so observations in different frames can be associated with one another.
3. **Measure change.** Use those correspondences to describe how the relevant objects move and how their motion changes over the video.
4. **Account for the camera.** Incorporate camera motion so object movement is not interpreted without considering movement of the viewpoint.
5. **Present evidence to the VLM.** Organize the complementary observations so the model can relate geometric information to the objects and events in the question, alongside the video’s visual context.

The abstract emphasizes that the representation includes both explicit directional meaning and quantitative magnitude. These are complementary: a direction label such as “left” is easy to interpret, while a numeric displacement can communicate how much movement occurred. A number without a reference frame can be ambiguous; a direction without magnitude can omit useful detail. The paper reports analyses supporting the importance of organizing geometry in a way language-based reasoning can use. The abstract does not give enough implementation detail to specify exact encodings, coordinate conventions, or camera-motion estimation algorithms, so those should not be guessed.

## A small worked example: separate object motion from camera shift

Here is a deliberately simple illustration of the bookkeeping, not a reproduction of the paper’s method. Suppose a tracked point on a person shifts from horizontal image coordinate $x_0=100$ pixels to $x_1=112$ pixels over $0.5$ seconds. A nearby background point shifts from $b_0=200$ pixels to $b_1=206$ pixels over the same interval. Treat the background shift as a simplified estimate of camera-induced image translation.

The person’s observed image displacement is:

$$
\Delta x_{person}=x_1-x_0=112-100=12\text{ pixels}.
$$

The background displacement is:

$$
\Delta x_{background}=b_1-b_0=206-200=6\text{ pixels}.
$$

Under this toy translation-only assumption, the person’s camera-adjusted displacement is $12-6=6$ pixels to the right. The corresponding average image-plane rate is $6/0.5=12$ pixels per second. The arithmetic is straightforward, but the interpretation has boundaries: pixels per second are not real-world speed, and one background point cannot generally describe complex camera rotation, zoom, perspective, or parallax. Real video geometry needs more careful modeling. The example shows why camera motion matters, not how the paper necessarily computes it.

## What the abstract reports, and what it does not

The authors report experiments across five video benchmarks and five VLMs, with substantial improvements in motion understanding and reasoning. The abstract says the framework outperforms visual prompting and supervised fine-tuning on average. It gives two example benchmark comparisons: average accuracy rises from 31.27% to 40.15% on TOMATO, and macro average precision (macro AP) on CameraBench rises from 33.70% to 60.21%.

Those are claims reported in the supplied abstract, not results independently verified here. They do not establish that every model or task improves, that the framework works on every kind of video, or that the measured gains transfer to a new dataset. The abstract does not list the other three benchmarks, detail evaluation protocols, provide uncertainty estimates, or explain every component’s contribution. Consult the paper for those specifics before making a research or deployment decision.

## Dataset and product capability brief

**product_capability:** A research workflow could pair video-question records with tracked object coordinates and derived motion features, then export selected numeric summaries as labeled plots for inspection. Such a workflow could help a team check whether object trajectories and camera-related fields look plausible before using them as evidence for a downstream model. It would not reproduce the paper’s frozen perception model, query grounding, tracking, or reasoning system.

**dataset_requirements:** A useful source table could include video ID, timestamp or frame index, question or object ID, track-point ID, image-space $x$ and $y$, and any documented camera-motion estimate, in CSV or another documented tabular format. TOMATO and CameraBench are named in the abstract as evaluation benchmarks, making them relevant candidates to investigate. Obtain data from their official project or paper pages where available, then verify access, annotations, terms, and redistribution rights; availability and licensing are not established by the abstract. Video files may require separate access and substantial storage.

**application_fit:** Video-understanding researchers, data curators, and evaluation teams could use a table of extracted measurements to inspect trajectories, compare ranges, and find suspicious or incomplete numeric records before a more substantive evaluation. The value is a quick visual check on the dataset-backed measurement layer, not an automated judgment about whether a VLM’s answer is correct. Keep the question, object identity, units, and coordinate convention with the data so plots retain context.

**mvp_scope:** Start with one legally accessible, small set of videos and a CSV export of manually checked or already available track measurements. Use the command-line utility below to create a scatter plot of two numeric columns, or a histogram of one. Record the chosen coordinate convention and omitted-row count. Do not add model inference, video decoding, significance testing, or claims of causal explanation to this minimal slice.

**feasibility_risks:** Track tables can be large and sparse, and a plot of image coordinates does not by itself distinguish object motion from camera motion. Column units, frame timing, missing values, and object identity require documentation. Dataset access and reuse terms need verification. The utility requires local Python and Matplotlib, while the full paper-style workflow would require additional perception and tracking components not specified by this tool. Evaluate any research system on suitable held-out data and an explicit protocol; a descriptive plot is not a benchmark result.

## Make a quick plot of motion measurements

The companion `csv-visualize` utility is deliberately smaller than the paper’s method. It reads UTF-8 CSV, selects numeric columns, and exports a labeled scatter plot or histogram using Matplotlib’s headless renderer. It can help inspect a prepared table of motion measurements, but it does not read video, track objects, estimate camera motion, or answer questions.

For example, if `measurements.csv` contains numeric columns named `x` and `y`, the exact scatter-plot command is:

```bash
bash csv-visualize.sh --file measurements.csv --x x --y y --output scatter.svg
```

The utility reports the output path, plot kind, number of included observations, and number of omitted rows as JSON. It skips rows with missing, nonnumeric, or nonfinite selected values. That makes the result descriptive of the complete finite observations that were plotted, not a statistical test. Check the omitted-row count and your data preparation before interpreting the picture. Scatter plots show association in the selected columns; they do not establish significance or causation.

## Assumptions, pitfalls, and practical reading

Any motion summary depends on what counts as the same object over time, how frames are sampled, and which coordinate system gives direction its meaning. Tracking errors can make a trajectory jump. Occlusion can leave gaps. Camera motion can complicate image-space displacement. A direction word such as “left” needs a declared viewpoint or coordinate convention. These are general engineering concerns for motion-data workflows, not additional findings attributed to the abstract.

For a CSV visualization, the equivalent discipline is simple: confirm that selected columns are numeric and correctly named, inspect missingness, document units, and do not confuse a clean plot with validation of the underlying measurements. The script uses CSV parsing and processes selected values row by row, storing valid points before plotting. If there are $n$ data rows, reading and collecting the selected values takes $O(n)$ time and $O(n)$ memory; rendering cost depends on the plot and plotting library. The script does not calculate inferential statistics, confidence intervals, or causal effects.

## Try these exercises

1. **A camera pans right by 4 pixels, while a tracked object shifts right by 9 pixels.** Under the same simplified translation-only assumption as the example, what is the adjusted image displacement? **Answer:** $9-4=5$ pixels right.
2. **Your plot reports 18 omitted rows.** Can you conclude those records were irrelevant? **Answer:** No. The utility omits rows with invalid selected numeric values. Investigate why they are missing or nonfinite and whether exclusion changes what the plot represents.
3. **A scatter plot shows object position increasing over time.** Does that prove the object accelerated? **Answer:** No. Position changing does not by itself establish acceleration; you would need appropriately timed observations and a suitable analysis, with camera effects and tracking quality considered.

## Reference

Xuejun Zhang, Jiateng Liu, Jeonghwan Kim, Cheng Qian, Jiarui Yao, Hui Ren, and Heng Ji, “Grounding Video Understanding in 4D Motion Evidence,” arXiv:2612.47136. [https://arxiv.org/abs/2612.47136](https://arxiv.org/abs/2612.47136)

---

Published 2026-12-30.

**Source:** [arXiv:2612.47136](https://arxiv.org/abs/2612.47136): *Grounding Video Understanding in 4D Motion Evidence* by Xuejun Zhang, Jiateng Liu, Jeonghwan Kim, Cheng Qian, Jiarui Yao, Hui Ren et al. (2026-12-29T18:35:23Z). Primary category: cs.CV. License metadata was not supplied.

This is an original explanatory note and product translation. Only public metadata and the abstract were used as research input; the paper is not redistributed.
