# Glossary

New concepts are appended as research notes are published.


<!-- publication:2026-10-02 -->

## 2026-10-02

Source note: [2026-10-02](articles/2026-10-02-duplicate-keys-join-multiplication.md).

### Join key

A column or set of columns used to identify corresponding records across tables. A key may repeat on one side when multiple observations belong to the same entity; uniqueness must be assessed according to the intended relationship, not inferred from the column’s label.

### Join cardinality

The relationship between the number of records on each side of a join for a key, commonly described as one-to-one, one-to-many, many-to-one, or many-to-many. Cardinality determines whether enrichment preserves row counts or multiplies them.

### Many-to-many join

A join in which at least one key value occurs multiple times on both sides. For a particular key with $m$ left rows and $n$ right rows, ordinary matching creates $m \times n$ pairs, which can substantially increase output rows.

### Duplicate row

A row whose recorded values match another row over the columns being compared. This is a statement about recorded values, not proof that the rows represent the same real-world event.

### Observation grain

The precise unit represented by one row, such as one purchase, one patient visit, or one station-day measurement. Stating the grain clarifies which repetitions are expected and what a valid unique identifier should distinguish.

### Surrogate identifier

A value assigned to identify a record when a natural, stable identifier is unavailable. It can preserve distinct records with identical measured fields, but a generated row number may depend on input order and should not be mistaken for a durable identity.

### Deduplication

Removing records judged redundant under an explicit rule, such as equality across selected columns or duplication of a known identifier. The rule determines what is considered redundant; deduplicating without understanding the data grain can erase valid observations.

### Unmatched key

A key value in one table for which no corresponding value exists in the other table. Unmatched keys can reflect incomplete coverage, inconsistent formatting, or genuine absence, and should be counted and interpreted rather than hidden.

### Finite numeric observation

A numeric value that is neither missing nor infinite nor NaN. Visualization and statistical routines often cannot use such values directly; handling them explicitly makes the analyzed sample size and omissions easier to report.


<!-- publication:2026-10-05 -->

## 2026-10-05

Source note: [2026-10-05](articles/2026-10-05-from-events-to-evidence-discrete-probability.md).

### Outcome space

The set of all possible outcomes in a probability model, often written as $\Omega$. In the discrete setting discussed here it is finite or countably infinite. Defining the space clearly prevents ambiguity about what the model treats as a possible result.

### Event

A subset of the outcome space. Its probability is the total probability assigned to its outcomes. Events can overlap, be disjoint, or contain one another, and these relationships determine how their probabilities combine.

### Probability measure

A function assigning probabilities to events, with probability zero for the empty event, probability one for the whole space, and countable additivity over disjoint events. For a discrete model, point probabilities determine the measure.

### Countable additivity

The rule that the probability of a countable union of pairwise disjoint events equals the sum of their probabilities. It is a core probability axiom and supports calculations that partition outcomes into non-overlapping cases.

### Conditional probability

The probability of an event $D$ given an event $C$ known to have occurred, defined as $P(C\cap D)/P(C)$ when $P(C)>0$. It restricts attention to outcomes inside $C$ and renormalizes their probabilities.

### Independence

A relationship between events in which their joint probability factors as the product of their probabilities. For two events, $P(C\cap D)=P(C)P(D)$. Mutual independence of a collection requires this factorization for every finite subcollection.

### Random variable

A function from outcomes to real numbers. It makes a numerical feature of a random experiment available for analysis, such as a count or measurement, and induces a distribution over its possible values.

### Expectation

The probability-weighted average of a random variable's values, defined in the discrete case by $E[X]=\sum_x xP(X=x)$ when the absolute expectation is finite. It summarizes a model and need not be a value observed in any one trial.

### Variance

The expected squared deviation from the mean, $E[(X-E[X])^2]$, when defined. It summarizes dispersion in squared units. Its square root, the standard deviation, is expressed in the original units of the variable.

### Relative entropy

A distribution-comparison quantity $H(Q\mid P)=\sum_x Q(x)\log(Q(x)/P(x))$ for discrete measures, with appropriate support and convergence conventions. It is generally asymmetric and is not an ordinary distance.


<!-- publication:2026-10-08 -->

## 2026-10-08

Source note: [2026-10-08](articles/2026-10-08-where-names-live-environments-scope-reproducible-analysis.md).

### Environment

An R structure that associates names with objects and participates in name lookup. The compartment metaphor is helpful for learning, but environments technically hold bindings or references rather than acting as literal boxes containing all object data.

### Binding

An association between a name and an object in an environment. Assigning a value commonly establishes or changes a binding; understanding bindings helps distinguish where a name is defined from the internal contents of the object it refers to.

### Global environment

The primary workspace environment for user-created or user-assigned names in an R session. `ls()` without an environment argument typically lists names there, not every function available through attached packages.

### Local environment

The environment associated with a function call. It contains the function’s arguments and local definitions, allowing common names to be used without automatically replacing identically named objects in the caller’s workspace.

### Lexical scoping

R’s approach to resolving names by considering the environment where code is defined and the connected environments used for lookup. Local definitions take precedence in the relevant lookup context, while unresolved names may be found outside the local call.

### Namespace

A package-related structure that controls function visibility and relationships such as imports. A package’s user-visible names do not necessarily expose all its internal support functions or fully describe its namespace implementation.

### Name masking

A situation in which one available definition of a name takes precedence over another during lookup, often because of the search path or local definitions. Package-qualified calls can make the intended function explicit.

### Pearson correlation

A statistic that summarizes the direction and strength of linear association between paired numerical variables. It ranges from -1 to 1 when defined, but does not by itself establish causation or detect every nonlinear relationship.

### Least-squares line

A line of the form $\hat{y}=b_0+b_1x$ whose coefficients minimize the sum of squared residuals for the observed pairs. Its slope and intercept summarize a linear fit, but do not prove that a linear model is adequate.

### Reproducibility

The ability to inspect and rerun an analysis with its inputs, steps, and relevant context made sufficiently explicit. Avoiding hidden dependence on an interactive global workspace is one practical contribution to reproducibility.


<!-- publication:2026-10-09 -->

## 2026-10-09

Source note: [2026-10-09](articles/2026-10-09-learning-resources-reproducible-plots.md).

### Working directory

The directory a command or program uses as its base for relative file paths. Knowing it helps explain why a data path resolves in one invocation but not another, and it makes project instructions more repeatable.

### Project-local environment

An isolated Python environment created for a particular project, with its own installed packages. It reduces conflicts with other projects and makes dependencies easier to document, though it does not by itself capture every detail of a computational system.

### CSV

A text-based table format in which rows are records and fields are separated by commas. A header row can give field names. CSV is convenient for exchange, but it does not inherently preserve types, units, or all metadata needed to interpret measurements.

### Scatter plot

A graph that represents paired numeric observations as points on horizontal and vertical axes. It can help reveal association, clusters, outliers, or changing spread, but it does not alone establish causality or statistical significance.

### Histogram

A display of a numeric variable in intervals called bins, with bar heights representing counts in those intervals. Its appearance depends partly on bin choices, so binning decisions matter when interpreting a distribution.

### Finite numeric value

A number that can be represented as a finite floating-point value, excluding values such as `NaN`, positive infinity, and negative infinity. The documented utility omits rows with nonfinite values in the fields required for the chosen plot.

### Omitted row

An input CSV row that the plotting utility cannot use because a required plotted field is blank, nonnumeric, or nonfinite. The count reports what happened during plotting; it does not explain the missingness or determine whether exclusion is statistically appropriate.

### Descriptive analysis

A summary or display that characterizes observed data, such as a mean, slope, scatter plot, or histogram. Descriptive results do not automatically support conclusions about statistical significance, causation, or a wider population.

### Ordinary least-squares slope

For a simple linear fit with an intercept, the slope is the sum of cross-products of centered x and y values divided by the sum of squared centered x values. It describes a fitted linear relationship in the analyzed data and is not by itself a causal effect.


<!-- publication:2026-10-13 -->

## 2026-10-13

Source note: [2026-10-13](articles/2026-10-13-scraped-data-to-honest-visual-evidence.md).

### Directed interaction

A relationship represented from one entity to another, such as an author quoting a second user. Direction matters: an interaction from A to B does not imply an equivalent interaction from B to A.

### Operational definition

A precise rule that turns an abstract idea into something observable or countable. Defining forum interaction as a reply or quotation creates a measurable variable, while also limiting what conclusions that variable can support.

### Heat map

A matrix-style visualization in which color encodes a value in each cell. It can reveal patterns in counts or measurements, but readers need labeled axes, a clear scale, and a definition of the encoded quantity.

### Dimensionality reduction

A family of methods that maps data with many features into fewer dimensions, often two for visualization. The reduced view necessarily simplifies the data and may distort some relationships.

### t-SNE

A nonlinear dimensionality-reduction method commonly used to visualize high-dimensional data by emphasizing local neighborhood structure. Its two-dimensional layout is exploratory; apparent global distances or clusters should not be treated as validated categories.

### Feature vector

An ordered list of numeric values representing one observation for analysis. Flattened image pixels can form a feature vector, but this representation may reflect color, alignment, and background as well as the object of interest.

### Percentile bootstrap

A resampling method that repeatedly draws observations with replacement, calculates a statistic for each resample, and uses selected quantiles of those statistics as interval endpoints. Its reliability depends on the sample and whether the resampling scheme matches the data structure.

### Sample standard deviation

A measure of spread calculated from deviations around the sample mean using $n-1$ in the denominator. It estimates variability in a sample and is undefined for a single observation.

### Nonfinite value

A parsed numeric value that is not finite, such as NaN or positive infinity. Many statistical summaries cannot meaningfully use such values, so they should be identified and handled explicitly rather than silently treated as ordinary measurements.

### Reproducible analysis

An analysis whose inputs, transformations, and settings are recorded sufficiently for another person to repeat the procedure and inspect the result. A fixed random seed helps with random procedures but cannot compensate for missing data provenance or undocumented cleaning.


<!-- publication:2026-10-14 -->

## 2026-10-14

Source note: [2026-10-14](articles/2026-10-14-reading-black-scholes-merton-call-greeks.md).

### Black–Scholes–Merton model

A model for pricing European options under assumptions that include constant volatility and a constant risk-free rate. The call formulas discussed here use no dividend yield. Its outputs depend on those assumptions and should not be treated as direct observations of market behavior.

### Greek

A partial derivative of an option's model value with respect to an input such as underlying price, time, volatility, or interest rate. Greeks describe local sensitivity while other inputs are held fixed, so they are approximations for small changes.

### Delta

The derivative of option value with respect to the underlying price. For a standard BSM European call it equals $N(d_1)$. It gives a local price sensitivity, not a constant hedge ratio across all market conditions.

### Gamma

The derivative of delta with respect to the underlying price, or equivalently the second derivative of option value with respect to that price. It indicates how quickly delta changes and can become large near expiry around the strike.

### Theta

A time sensitivity whose sign depends on convention. In the formula presented, theta measures change per year as valuation time advances with maturity fixed. Its value depends on the model inputs and is not universally negative.

### Vega

The derivative of option value with respect to volatility. When volatility is represented as a decimal, a one-percentage-point change is a change of 0.01, so the approximate price response is 0.01 times vega.

### Rho

The derivative of option value with respect to the risk-free rate. With the rate expressed as a decimal, a one-percentage-point rate change corresponds to a 0.01 change in the input and an approximate price response of 0.01 times rho.

### Time to maturity

The remaining life of an option, written $\tau=T-t$ when $t$ is valuation time and $T$ is maturity. It appears in the BSM formulas through terms such as $\sqrt{\tau}$ and must be positive for the displayed Greek formulas.

### Standard normal CDF

The function $N(x)$ gives the probability that a standard normally distributed random variable is less than or equal to $x$. It appears in the BSM call delta and in the discounted-strike component of the call formulas.

### Probability density function

The standard normal density, written $\phi(x)$, gives the density value at $x$. In the BSM call formulas it appears in gamma, theta, and vega, and is distinct from the cumulative probability $N(x)$.


<!-- publication:2026-10-15 -->

## 2026-10-15

Source note: [2026-10-15](articles/2026-10-15-editing-matrices-without-losing-track-of-their-shape.md).

### Matrix

A two-dimensional R object whose elements all have a common atomic type. A matrix is stored as a vector with a dimension attribute, which helps explain why subsetting can simplify it to a vector when one dimension has length one.

### Subsetting

Selecting parts of an object, commonly with square brackets in R. Matrix subsetting uses separate row and column indices, and the order of supplied positive indices controls the order of selected values.

### Negative index

An index value below zero that specifies a position to omit from a selection in R. Negative indices can be combined to exclude multiple positions, but they cannot be mixed with positive indices within the same indexing dimension.

### Dimension dropping

R's default simplification of some subset results when a dimension has length one. A one-column or one-row matrix may become a vector, so code that depends on matrix shape should use `drop = FALSE`.

### Column-major order

The order R uses to traverse matrix elements: it proceeds down rows within a column, then moves to the next column. Replacement values for a multi-cell matrix selection are assigned according to this traversal order.

### Recycling

The reuse of a shorter vector to fill a longer target in R. For replacement, a value may be repeated across selected cells; when the lengths do not align appropriately, warnings or unintended assignments can result.

### Replacement assignment

An operation using the assignment form of indexing, such as `M[2, ] <- values`, to change selected elements. Correctness depends on target positions, traversal order, and the length and meaning of replacement values.

### Ragged row

A CSV record with a different number of fields from the header. It may indicate malformed input or irregular source data; a profile should report it rather than quietly treating its fields as aligned with the declared columns.

### Descriptive statistic

A summary that characterizes observed data, such as a mean, minimum, or maximum. Such a summary alone does not establish statistical significance, explain a causal mechanism, or justify excluding or changing observations.


<!-- publication:2026-10-16 -->

## 2026-10-16

Source note: [2026-10-16](articles/2026-10-16-recommenders-need-more-than-a-good-guess.md).

### Recommender system

A system that selects, ranks, filters, or predicts items using information about users, items, context, or their interactions. Its goal is often to help people find useful options, not merely to reproduce a preference score.

### Explicit feedback

A deliberate user-provided signal, such as a star rating or a like. It is comparatively direct evidence of a stated judgment, but users may provide it for only a small subset of the items they encounter.

### Implicit feedback

A behavior recorded by a system, such as a click, purchase, or viewing duration. It can be plentiful, but its interpretation is ambiguous and should not automatically be treated as an explicit preference rating.

### Collaborative filtering

A family of recommendation methods that uses patterns in interactions among users and items. User-user approaches compare people’s behavior; item-item approaches compare how items are treated across users.

### Content-based recommendation

A method that uses item attributes, such as topic or genre, to identify items related to a user’s observed interests. It depends on useful item descriptions and may repeatedly surface similar kinds of content.

### Cold start

The difficulty of making useful recommendations when a new user, item, or system has little interaction history. Popularity, onboarding questions, or item attributes can help, but each relies on different assumptions.

### Root mean squared error

A prediction metric calculated as the square root of the average squared difference between predicted and observed numeric values. It summarizes error magnitude in the target's units, but does not by itself measure discovery or recommendation variety.

### Coverage

A measure of how much of a possible user or item set a recommender actually serves. A system can have accurate predictions for a narrow set of familiar items while offering limited coverage.

### Missing value

A value that is absent or unavailable in a dataset. In recommendation data, an unrecorded rating is generally not equivalent to a negative rating because the user may never have seen or evaluated the item.


<!-- publication:2026-10-19 -->

## 2026-10-19

Source note: [2026-10-19](articles/2026-10-19-homogeneous-systems-solution-sets.md).

### Homogeneous system

A linear system written $AX=0$, with a zero right-hand-side vector. It always has the trivial solution $X=0$, and it may also have nonzero solutions when the columns of $A$ are linearly dependent.

### Trivial solution

The solution $X=0$ of a homogeneous system. It exists for every coefficient matrix because multiplying any matrix by the zero vector gives the zero vector. The term distinguishes it from any nonzero solution.

### Null space

The set of all vectors $Z$ satisfying $AZ=0$. It is a subspace and describes directions in the input that produce no change in the output. For a consistent equation $AX=B$, it supplies all offsets from any particular solution.

### Particular solution

One specific vector $P_0$ satisfying an inhomogeneous equation $AP_0=B$. If the system is consistent, every solution can be written as $P_0+Z$ for some null-space vector $Z$.

### Free variable

A variable associated with a nonpivot column in a row-echelon form. It can be chosen independently, while pivot variables are determined by the equations. A free variable in a homogeneous system yields nontrivial solutions.

### Pivot column

A column containing a leading entry in row-echelon form. Its variable is a pivot variable, determined by the free variables. The number of pivot columns equals the rank of the matrix.

### Rank

The number of pivot columns in a matrix’s row-echelon form. For an $m\times n$ matrix, rank determines the number of free variables in $AX=0$ through the rank-nullity relation: $n-\operatorname{rank}(A)$.

### Consistency

A system is consistent if at least one vector satisfies all its equations. The description of an inhomogeneous solution set as a particular solution plus null-space directions applies only when the system is consistent.

### Bootstrap resampling

A computational procedure that repeatedly samples observations with replacement from the observed data. Here each resample has the original sample size, and its mean contributes to an empirical distribution of bootstrap means.

### Percentile interval

An interval formed from selected lower and upper quantiles of bootstrap estimates. It summarizes resampling variation under the chosen procedure; by itself it is not a significance test or evidence of causation.


<!-- publication:2026-10-20 -->

## 2026-10-20

Source note: [2026-10-20](articles/2026-10-20-financial-history-forecasts-uncertainty.md).

### Financial forecast

An estimate of future financial outcomes based on available information, a model or judgment, and stated assumptions. A forecast is conditional rather than certain, and its usefulness depends on whether its inputs and method suit the decision being considered.

### Budget

A plan that allocates expected revenue, expenses, cash, or investment across activities and periods. Budgets translate assumptions and organizational priorities into operational targets, which can later be compared with actual results.

### Time series

A set of observations indexed in time, often at regular intervals such as weeks, months, or quarters. Ordering matters: trend, seasonality, autocorrelation, and structural breaks can affect analysis and make random resampling or splitting inappropriate.

### Bootstrap

A resampling procedure that repeatedly draws observations with replacement from an observed sample and recalculates a statistic. It approximates the statistic's sampling variability under the assumption that the observed sample is a suitable resampling population.

### Percentile bootstrap interval

An interval formed from selected quantiles of bootstrap statistic estimates. Its endpoints reflect the chosen resampling procedure and quantile convention; it does not automatically describe future individual outcomes or correct a poorly representative sample.

### Scenario analysis

A comparison of outcomes under alternative sets of assumptions, such as different demand or cost conditions. Scenarios clarify sensitivity to assumptions but are not probabilities unless a probability model is explicitly supplied and justified.

### Monte Carlo simulation

A computational method that repeatedly samples uncertain inputs from specified distributions and passes them through a model. It can show consequences of modeled uncertainty, but results depend on the input distributions, dependencies, and model structure.

### Forecast validation

Evaluation of forecasts against observations not used to fit the model, using a design and error measures appropriate to the task. For time-ordered data, chronological evaluation often better mimics real forecasting than a random split.


<!-- publication:2026-10-21 -->

## 2026-10-21

Source note: [2026-10-21](articles/2026-10-21-csv-command-line-statistics.md).

### Command-line pipeline

A sequence of programs connected so that one program’s output becomes another’s input. Pipelines make it easy to combine focused transformations, but each step must agree about formats, delimiters, and errors. A successful pipeline does not guarantee that the resulting data or statistical interpretation is correct.

### Mean error

The arithmetic mean of signed differences between paired values. In the article’s example, error is defined as forecast minus observation, so a negative mean indicates forecasts below observations among the analyzed pairs. Reversing the subtraction reverses the sign.

### Mean absolute error

The average of the absolute values of prediction errors. Taking absolute values prevents positive and negative errors from canceling. MAE retains the units of the measurements and describes average error magnitude for the evaluated records.

### Reproducible workflow

A documented sequence of inputs, transformations, and calculations that can be run again to inspect or recreate a result. Reproducibility benefits from preserving source data, recording commands and assumptions, and making decisions about exclusions and conversions explicit.


<!-- publication:2026-10-23 -->

## 2026-10-23

Source note: [2026-10-23](articles/2026-10-23-eigenvectors-directions-matrices.md).

### Eigenvector

A nonzero vector whose direction is unchanged by multiplication by a particular square matrix, except that the result may be scaled or reversed. Its length is not unique: every nonzero scalar multiple of an eigenvector is also an eigenvector for the same eigenvalue.

### Eigenvalue

The scalar that describes how a matrix scales an associated eigenvector. A positive value preserves direction, a negative value also reverses it, and zero maps that vector to zero. Eigenvalues do not, by themselves, express scientific importance.

### Identity matrix

A square matrix with ones on its main diagonal and zeros elsewhere. Multiplying a vector by the identity leaves it unchanged, so the expression lambda I converts a scalar into a matrix that can be subtracted from another matrix of the same size.

### Characteristic equation

The equation det(A minus lambda I) equals zero. Its roots are the eigenvalues of a square matrix. It explains the algebraic condition for eigenvalues, although directly expanding this polynomial is generally not the preferred numerical method for large matrices.

### Covariance matrix

A matrix that collects feature variances on its diagonal and pairwise covariances off the diagonal. Its eigenvectors describe orthogonal directions of variation, and its eigenvalues give the variance along those directions when the matrix is a valid covariance matrix.

### Principal component analysis

A method that finds ordered, orthogonal directions of variation in multivariate data, commonly by decomposing a covariance matrix or using an equivalent computational approach. PCA summarizes variation; it does not by itself establish causation, significance, or scientific relevance.

### Scree plot

A plot of eigenvalues or component variance in descending order. It helps inspect how variance is distributed across components. A sharp decline can suggest a compact representation, but the visual pattern is not a formal proof of a specific number of causes or groups.

### Singular matrix

A square matrix with determinant zero and a nontrivial null space. In the eigenvalue derivation, A minus lambda I must be singular so that it can map a nonzero eigenvector to zero.

### Singular value decomposition

A matrix factorization that represents a matrix using orthogonal directions and nonnegative singular values. It is widely used for dimensionality reduction and compression. Its relationship to eigen-decomposition is close, but the two are distinct procedures with different applicable matrix requirements.


<!-- publication:2026-10-26 -->

## 2026-10-26

Source note: [2026-10-26](articles/2026-10-26-american-option-delta-hedging-lsm-single-path.md).

### Finite difference

A numerical approximation to a derivative formed from function values at nearby inputs. A centered estimate divides the difference between upper and lower bumped values by the distance between those inputs.

### Least-squares Monte Carlo

A simulation method that estimates continuation value by regressing future cash-flow information on current state variables. For American options, the estimate supports comparisons between exercising now and continuing.

### Continuation value

The estimated value of retaining an option rather than exercising immediately. In an LSM procedure, it is approximated from simulated outcomes and a chosen regression representation of the state.

### Exercise boundary

The region of state space where immediate exercise is preferred to continuation under a valuation model. Estimates near this boundary can be sensitive because small state changes may alter the exercise decision.

### Regression basis

The collection of functions of state variables used as predictors in a regression, such as constants, powers, or interaction terms. Its flexibility affects approximation bias and the risk of fitting simulation noise.

### Hedge rebalancing

Updating positions in instruments such as the underlying asset and a bond as time and market states change. Rebalancing at discrete times leaves exposure to movements between updates.

### In-sample bias

Optimistic apparent performance that can arise when the same simulated observations influence both a fitted strategy and its evaluation. Separate evaluation paths help measure generalization under the modeled process.


<!-- publication:2026-10-27 -->

## 2026-10-27

Source note: [2026-10-27](articles/2026-10-27-recursion-smaller-problems.md).

### Recursion

A computational technique in which a function solves a problem by calling itself on a reduced or simpler instance. A sound recursive definition specifies when to stop and how results from smaller instances contribute to the current result.

### Base case

A condition that returns an answer without making another recursive call. Base cases define the smallest or terminal inputs the function handles, such as an empty list contributing zero to a sum.

### Recursive case

The part of a recursive definition that handles a nonterminal input by transforming it and invoking the function on smaller subproblems. It must make progress toward a base case for termination to be established.

### Direct recursion

A call pattern in which a function invokes itself in its own body. Direct recursion may involve one call or several calls per invocation, and still requires a valid stopping condition and a termination argument.

### Mutual recursion

A call pattern in which two functions invoke each other, directly or through their definitions. For example, parity tests can alternate between even and odd functions while reducing an integer toward a base case.

### Indirect recursion

A call cycle in which a function eventually calls itself through one or more other functions. Mutual recursion is a common two-function form; longer cycles can involve additional functions and need the same care with termination.

### Termination

The property that an algorithm finishes after a finite amount of work for inputs within its stated domain. A termination argument identifies a quantity that progresses toward a base case, such as a list length that decreases on every call.

### Call stack

Runtime-managed storage for active function calls, including information needed to resume a caller after a nested call returns. Deep recursion consumes stack space and can exceed runtime limits even when an algorithm’s total work is otherwise acceptable.

### Tree traversal

A systematic visit to nodes in a tree structure. Recursive traversal follows child links and combines or processes results; its correctness and cost depend on assumptions such as finite structure and absence of cycles.

### Additive identity

The value zero, which leaves any valid number unchanged under addition: $x+0=x$. It is the natural result for summing an empty collection and lets recursive sums handle missing branches consistently.


<!-- publication:2026-10-28 -->

## 2026-10-28

Source note: [2026-10-28](articles/2026-10-28-room-to-move-open-closed-sets.md).

### Open set

A subset of the real numbers is open when each point in it has a positive-radius neighborhood contained entirely in the set. The radius can vary from point to point, so points near a boundary may have less room than points near the middle.

### Closed set

A set is closed in the real line when its complement in the real line is open. This definition depends on the ambient space: changing the space in which the complement is taken can change which sets count as closed.

### Neighborhood

A neighborhood of a real number is an open interval containing that number. To establish openness, one must find at least one neighborhood around every point of the set that remains within the set.

### Complement

The complement of a set consists of the elements in the stated ambient space that are not in the set. Complement notation makes closedness precise and supports proofs using De Morgan's laws.

### De Morgan's law

A set identity relating complements to unions and intersections. In particular, the complement of an intersection is the union of the complements, which lets us prove that arbitrary intersections of closed sets are closed.

### Nested intervals

A sequence of intervals is nested when each later interval is contained in the previous one. For nonempty closed bounded intervals in the real line, all intervals in such a sequence share at least one point.

### Completeness

The real numbers are complete in the sense that bounded nonempty sets have least upper bounds in the real line. This property supports the nested-interval result and distinguishes the real numbers from the rationals.

### Finite sample

A finite sample is a limited collection of observed data values used for analysis. A bootstrap procedure resamples from these observed values, so it does not automatically account for features of the study design that were not encoded in them.


<!-- publication:2026-10-30 -->

## 2026-10-30

Source note: [2026-10-30](articles/2026-10-30-scores-to-classification-decisions-metrics.md).

### Sigmoid function

The function $\sigma(z)=1/(1+e^{-z})$ maps any finite real score to a value strictly between zero and one. In logistic classification it transforms a linear score into a probability-scale estimate, though calibration is not guaranteed merely by applying the function.

### Classification threshold

A chosen probability or score boundary used to convert a continuous model output into a discrete class. The threshold determines which observations receive positive predictions and therefore changes the confusion-matrix counts and threshold-specific metrics.

### Confusion matrix

A table crossing predicted classes with observed classes. In binary classification it contains true positives, false positives, true negatives, and false negatives, making the kinds of correct and incorrect decisions visible rather than compressing them into one score.

### Precision

The fraction of positive predictions that are actually positive: $TP/(TP+FP)$. It is also called positive predictive value. Precision is undefined when there are no predicted positives, and its observed value depends on the population and class prevalence.

### Recall

The fraction of actual positives identified by the classifier: $TP/(TP+FN)$. Also called sensitivity or true positive rate, it is undefined if there are no actual positives. High recall does not by itself imply few false alarms.

### F1 score

The harmonic mean of precision and recall, $2PR/(P+R)$. It rewards balance between those two measures but does not incorporate true negatives or explicit error costs, so it is not a universal measure of classifier quality.

### ROC AUC

The area under a receiver operating characteristic curve, which plots true positive rate against false positive rate over score thresholds. It summarizes ranking discrimination, not calibration or a particular operating threshold, and does not establish causation.

### Precision-recall curve

A plot of precision against recall as a classification threshold varies. It focuses on positive-class retrieval and is often informative with class imbalance. Its baseline is related to positive prevalence, and area summaries depend on the calculation convention.

### Decile analysis

A ranking procedure that sorts observations by score and partitions them into ten groups. It describes how outcomes concentrate across score bands, but results can depend on tie handling and the rule used to form groups.

### Kolmogorov-Smirnov statistic

A measure of the greatest separation between cumulative distributions of two groups, often positive and negative cases ranked by model score. A report should state whether it uses the maximum signed difference or maximum absolute difference.


<!-- publication:2026-11-02 -->

## 2026-11-02

Source note: [2026-11-02](articles/2026-11-02-csv-visualization-clear-evidence.md).

### Missing data

Values that are unavailable or unrecorded for one or more observations. Missingness may be random or related to the measured process, so excluding incomplete rows can change which population or period a visualization represents.

### Correlation

A numerical summary of the direction and strength of a specified form of association between variables. Pearson correlation measures linear association and can be affected by outliers; it does not demonstrate a causal relationship.

### Sample covariance

A measure of how two variables vary together in a sample, calculated from paired deviations around their sample means. Its units combine the units of both variables, so its magnitude is less directly interpretable than a unitless correlation.

### ETL

Extract, transform, and load: a data workflow that obtains information from sources, reshapes or cleans it, and writes it to a destination. In reporting, explicit ETL steps make recurring outputs easier to audit and reproduce.

### Headless renderer

A graphics backend that generates image files without opening a graphical window or requiring a desktop display. It is useful for command-line jobs, automated pipelines, and servers, but does not change the statistical meaning of the figure.


<!-- publication:2026-11-03 -->

## 2026-11-03

Source note: [2026-11-03](articles/2026-11-03-why-calibrate-a-pricing-model.md).

### Market completeness

A market is complete when traded assets can replicate every payoff under consideration. In a finite-state, one-period setting, this means every state-contingent payoff vector can be formed as a linear combination of traded-asset payoff vectors.

### Replication

Replication is constructing a portfolio of traded assets whose payoff matches a target claim in every possible state. If the portfolio can be established for a known cost, no-arbitrage ties the claim’s price to that cost.

### No-arbitrage

A restriction excluding a trading strategy that requires no net investment, has no possibility of loss, and offers a strictly positive gain in at least one possible state. It constrains prices but does not always determine a unique price for unreplicable claims.

### Risk-neutral measure

A probability measure under which appropriately discounted traded asset prices satisfy the martingale condition. In an incomplete market, multiple such measures may be consistent with the same observed traded-asset prices.

### Market incompleteness

A condition in which some possible future payoffs cannot be replicated using the available traded assets. This leaves room for multiple no-arbitrage prices and makes hedging an approximation for unreplicable risks.

### Calibration

The process of choosing model parameters, or a pricing rule within a model class, to make model outputs agree with selected market observations. Results depend on the instruments, quotes, weights, constraints, and fitting method used.

### Model identification

The extent to which observations determine a unique model parameter value or pricing rule. A calibration optimizer returning one answer does not by itself establish identification; alternative settings may fit almost as well.

### Residual hedging error

The mismatch between a claim’s payoff and the payoff of a hedge when exact replication is unavailable. Its size can depend on the instruments traded, rebalancing strategy, model, and realized path.

### Plain-vanilla option

A comparatively standard option contract, such as a call or put with conventional payoff terms. Liquid plain-vanilla prices are often used as calibration inputs because they provide market observations across strikes and maturities.


<!-- publication:2026-11-04 -->

## 2026-11-04

Source note: [2026-11-04](articles/2026-11-04-thinking-in-supersteps-pagerank-pregel.md).

### Pregel

A model for large-scale graph computation in which vertices process messages in repeated supersteps. Each vertex applies a local update rule, may send messages to neighbors, and can become inactive when it has no further work. The framework coordinates execution across the graph.

### Superstep

One round of a Pregel-style computation. Vertices process the messages available for that round, update their state, and send messages for later processing. Repeating supersteps lets information propagate across multiple hops in a graph.

### Message passing

A way to express graph algorithms by having a node send information to neighboring nodes, which then aggregate received information to update their state. PageRank messages carry a sender’s score contribution after it has been divided among outgoing links.

### PageRank

An iterative score for nodes in a directed graph. A node receives contributions from incoming neighbors, with each neighbor’s contribution divided across its outgoing links, alongside a baseline teleportation term. The score depends on graph structure and modeling choices.

### Damping factor

A parameter, usually written as $d$, that controls the proportion of the PageRank update attributed to propagated link contributions. The remaining proportion is assigned to the baseline term. Its value affects the resulting scores and is a modeling choice.

### Outgoing degree

The number of directed edges leaving a node under the graph representation being analyzed. In the basic PageRank recurrence, a sender divides its score by this number so that its contribution is shared among its outgoing neighbors.

### Dangling node

A node with no outgoing edges. The basic link-following PageRank rule cannot distribute this node’s score to destinations, so an implementation needs a defined policy, such as redistributing that score across the graph.

### Convergence tolerance

A threshold used to decide whether successive iterative results are sufficiently close according to a chosen change measure. Falling below the threshold means updates are small under that measure; it does not prove that a model is correct or that a result is useful.


<!-- publication:2026-11-05 -->

## 2026-11-05

Source note: [2026-11-05](articles/2026-11-05-collatz-matrices-functional-graphs.md).

### Collatz map

The integer function that sends an even positive integer $k$ to $k/2$ and an odd positive integer $k$ to $3k+1$. Iterating it produces a sequence whose eventual arrival at 1 is the subject of the Collatz conjecture.

### Truncated graph

A graph formed by retaining only a finite selection of states from a larger transition system. In this article the vertices are $1$ through $n$; a transition whose destination exceeds $n$ is omitted, producing a vertex with no in-range outgoing edge.

### Adjacency matrix

A matrix encoding directed edges between vertices. With the convention used here, column $j$ records the destination of the edge from vertex $j$, so an in-range transition contributes a 1 in row $f(j)$.

### Functional graph

A directed graph where each vertex has at most one outgoing edge. Following edges from a vertex either leaves the chosen finite set or eventually repeats a vertex, creating a directed cycle.

### Characteristic polynomial

For a square matrix $A$, the polynomial $\det(xI-A)$ whose roots are the eigenvalues, counted with algebraic multiplicity. For a functional graph matrix, its factors reflect the lengths of contained cycles and the number of vertices outside those cycles.

### Algebraic multiplicity

The multiplicity of an eigenvalue as a root of a matrix’s characteristic polynomial. For eigenvalue zero it counts the total sizes of all zero-eigenvalue Jordan blocks, not necessarily the number of those blocks.

### Nullity

The dimension of a matrix’s kernel, the set of vectors it maps to zero. In Jordan form, the nullity equals the number of Jordan blocks associated with eigenvalue zero.

### Jordan block

A square matrix block with one eigenvalue on its diagonal and, for a standard Jordan block, ones immediately above the diagonal. Its size describes how generalized eigenvectors contribute to the matrix’s structure.

### Reproducible computation

A computational result accompanied by enough information to repeat and audit it, such as input data, code or commands, parameters, and software context. A reproducible finite search verifies its stated range, but does not prove a claim beyond that range.


<!-- publication:2026-11-06 -->

## 2026-11-06

Source note: [2026-11-06](articles/2026-11-06-correlation-regression-shape-of-relationship.md).

### Pearson correlation coefficient

The statistic $r$, calculated from paired quantitative observations, that measures the direction and strength of their linear association. It ranges from -1 to 1 and can be strongly affected by outliers.

### Regression

A family of methods that models an outcome in relation to one or more predictors. Regression is directional because the model identifies an outcome, but a fitted association does not by itself establish a causal effect.

### Paired observations

Measurements of two variables linked to the same observational unit, such as two readings from one participant. Correct pairing is essential for calculating and interpreting a correlation.

### Linear association

A pattern in which values tend to vary along a straight-line trend. Pearson's $r$ summarizes this pattern, but may be near zero when a clear nonlinear relationship is present.

### Null hypothesis

A statistical statement used as a reference for a test. In the standard correlation test discussed here, the null specifies that the population linear correlation is zero; it does not assert that every possible kind of association is absent.

### Degrees of freedom

A quantity that identifies the reference $t$ distribution for the usual test of a zero correlation. For the standard test with $N$ paired observations, the degrees of freedom are $N-2$.

### P-value

Under a specified null model and its assumptions, the probability of obtaining a test statistic at least as extreme as the observed one. It is not the probability that the null hypothesis is true, nor a measure of effect size.


<!-- publication:2026-11-09 -->

## 2026-11-09

Source note: [2026-11-09](articles/2026-11-09-reading-networks-without-losing-the-plot.md).

### Graph

A mathematical representation consisting of nodes and edges. A graph models entities and relationships, and may be directed, weighted, or allow loops and parallel edges depending on its construction.

### Node

An entity represented in a graph, also called a vertex or actor in some fields. Nodes can carry attributes such as type, location, or measured characteristics.

### Edge

A represented relationship between nodes, also called a link, tie, or arc. An edge may be directed or undirected and may carry attributes such as weight, time, or category.

### Degree

The number of edges incident to a node, or, in a simple graph, its number of direct neighbors. Directed graphs distinguish incoming degree from outgoing degree.

### Density

The fraction of all possible edges that are present under a graph’s assumptions. The possible-edge count differs for directed and undirected graphs and commonly excludes loops in simple graphs.

### Path

A sequence of connected edges that does not revisit nodes, except that a closed path may return to its starting node. Shortest-path distance is often measured by the minimum number of edges between nodes.

### Connected component

A maximal set of nodes in which every pair can reach one another by paths. Directed graphs distinguish strong connectivity, which respects edge directions, from weak connectivity, which ignores them.

### Clustering coefficient

A local measure of how many possible edges among a node’s neighbors actually exist. In a simple undirected graph, it is the neighborhood’s edge count divided by the maximum possible count.

### Centrality

A family of measures describing different aspects of a node’s structural position. Degree, closeness, betweenness, and eigenvector centrality answer different questions and should not be treated as interchangeable measures of importance.

### Modularity

A measure comparing the observed fraction of within-community edges with an expected fraction under a specified random-network baseline. Its value depends on the graph and analytical method; it does not prove that communities are uniquely defined.


<!-- publication:2026-11-10 -->

## 2026-11-10

Source note: [2026-11-10](articles/2026-11-10-choose-measurement-before-plot.md).

### Numerical data

Values that represent measured quantities or counts, for which arithmetic comparisons can be meaningful. Numerical data may be discrete, such as event counts, or continuous in principle, such as duration or temperature. Units and measurement precision remain important to interpretation.

### Categorical data

Values that identify groups or labels rather than measured amounts. Categories may be stored as words or numeric codes, but the codes do not acquire arithmetic meaning merely because they are numbers. Summaries such as means of arbitrary category codes are generally not interpretable.

### Ordinal data

Categorical levels with a meaningful order, such as low, medium, and high. The ordering supports comparisons of rank, but does not by itself establish equal distances between adjacent levels. Treating ordinal codes as measurements requires additional justification.

### Discrete data

Numerical values that arise from a countable set, often integers such as numbers of visits or defects. A discrete variable cannot take every possible value in an interval under its measurement definition, though recorded data may be transformed or grouped.

### Continuous data

A numerical quantity that can in principle take arbitrarily fine values over a range. Actual instruments and data formats record finite precision, so observed values are rounded or otherwise limited representations of the underlying measurement.

### Mean

The arithmetic average, calculated as the sum of observations divided by their number. It uses every value and is therefore sensitive to extreme observations. Its units match the measured variable when observations share compatible units.

### Median

The middle value after observations are sorted. With an even number of observations, it is conventionally the mean of the two central values. The median describes central position and is less affected by a single extreme value than the arithmetic mean.

### Sample variance

A measure of squared spread around the sample mean, commonly computed by dividing the sum of squared deviations by $n-1$. This convention estimates population variance under particular sampling assumptions. Its units are the square of the original measurement units.


<!-- publication:2026-11-11 -->

## 2026-11-11

Source note: [2026-11-11](articles/2026-11-11-scores-to-classification-decisions.md).

### Logit

A real-valued score that, for logistic models, is commonly transformed to probability scale with the sigmoid. A logit is not itself a probability and can take any finite real value.

### Sigmoid

The function $1/(1+e^{-z})$, which maps a real-valued input to a value between zero and one. Applying it creates probability-scale scores, but does not by itself ensure that those scores are calibrated probabilities.


<!-- publication:2026-11-12 -->

## 2026-11-12

Source note: [2026-11-12](articles/2026-11-12-rust-webassembly-scientific-computing.md).

### WebAssembly (Wasm)

A standardized binary instruction format that compatible runtimes can execute, including browser runtimes. Compiling Rust to Wasm can make computation available in a web application, but does not by itself define a JavaScript interface, guarantee speed, or ensure scientific reproducibility.

### Microservice

A separately deployed software service that communicates with other components through a defined interface, often over a network. It can support independent operation and updates, but also introduces concerns such as validation, versioning, security, and deployment.

### Ordinary least squares

A fitting method that chooses model coefficients to minimize the sum of squared residuals. For a simple line predicting response $y$ from predictor $x$, it yields a slope and intercept, but does not alone justify causal or predictive claims.

### Residual

The difference between an observed response and its fitted or predicted response. For a fitted line, the residual at a particular observation is $y-\hat{y}$; examining residuals can reveal patterns that a single correlation value hides.

### Finite value

A numerical value that is not positive infinity, negative infinity, or NaN. Statistical calculations commonly require finite inputs because nonfinite values can make means, sums, or reported results unusable.

### Paired observation

A matched set of measurements in which each predictor value and response value belong to the same case or experimental unit. Correlation and simple regression require preserving these pairings rather than independently rearranging the columns.

### Centered sums

Sums of products or squared deviations measured relative to variable means. $S_{xx}$ and $S_{yy}$ describe variation in each variable, while $S_{xy}$ describes their joint variation; together they determine the simple least-squares slope and Pearson correlation.


<!-- publication:2026-11-16 -->

## 2026-11-16

Source note: [2026-11-16](articles/2026-11-16-clusters-are-evidence-not-verdicts.md).

### Clustering

An unsupervised procedure that groups observations according to a chosen definition of similarity. It can reveal candidate structure when labels are unavailable, but its output depends on the features, preprocessing, distance, and algorithm used.

### Distance measure

A rule for quantifying dissimilarity between observations, such as Euclidean distance. A distance measure gives meaning to proximity in the analysis, so its suitability depends on the data representation and scientific question.

### Standardization

A transformation that typically subtracts a feature's mean and divides by its standard deviation, putting features on a common scale. It changes their relative influence in distance calculations and should be justified rather than applied automatically.

### Linkage

A rule in hierarchical clustering for defining the distance between two groups of observations. Single, complete, and average linkage summarize between-group distances differently, so they can yield different dendrograms and partitions.

### Dendrogram

A tree-like visualization of the sequence in which a hierarchical clustering method joins observations or groups. Choosing a cut through the tree determines a partition, so a displayed cut is an analytical decision rather than an intrinsic label.

### Robustness

The extent to which an analytical pattern persists under reasonable changes, such as alternative preprocessing choices or subsets of observations. Robustness checks can expose dependence on particular decisions, but do not establish that a pattern is true or meaningful.

### Subset analysis

Repeating an analysis on selected portions of the observations to examine sensitivity to which cases are included. Membership changes can be informative, but comparisons should focus on shared observations because cluster labels are arbitrary.

### Independent data set

A separate collection of observations not used to generate the original clustering interpretation. Testing a proposed pattern on independent data can assess whether it generalizes beyond the sample that suggested the hypothesis.


<!-- publication:2026-11-18 -->

## 2026-11-18

Source note: [2026-11-18](articles/2026-11-18-business-questions-data-evidence.md).

### Business-centric data science

An approach to analysis that begins with an organizational objective and asks how data can inform a decision serving that objective. It still requires technical rigor, but treats methods as means rather than ends and makes the intended value explicit.

### Unit of analysis

The entity represented by one observation in an analysis, such as an order, customer, delivery attempt, or day. Defining it prevents accidental mismatches between the rows being counted and the question being asked.

### Percentage point

The arithmetic difference between two percentages. A change from 30 percent to 15 percent is a decrease of 15 percentage points; its relative decrease is 50 percent. Keeping these expressions distinct avoids ambiguity.

### Confounding

A situation in which another factor is associated with both an intervention or exposure and an outcome, making a simple comparison difficult to interpret causally. Descriptive differences alone do not rule out confounding.

### Outcome definition

The explicit rule that determines what counts as the measured result, including its units, time window, and treatment of edge cases. Clear definitions make comparisons interpretable and reduce opportunities to change the measure after seeing results.


<!-- publication:2026-11-19 -->

## 2026-11-19

Source note: [2026-11-19](articles/2026-11-19-arrays-to-reproducible-visualization.md).

### Array

A structured collection of values arranged along one or more axes, typically with a common data type. Its shape and type govern which numerical operations are valid and how results should be interpreted.

### Shape

A tuple describing the length of an array along each axis. For example, `(3, 4)` identifies three rows and four columns, for 12 elements total.

### Dimension (ndim)

The number of axes in an array. A one-dimensional vector has one axis, while a table-like array commonly has two. Dimension count alone does not explain what each axis represents.

### Reshape

An operation that changes an array's arrangement while preserving its values and total element count. A reshape is only possible when the products of the old and new dimensions match.

### Element-wise operation

An operation applied separately to corresponding array elements, such as adding values in matching positions. It differs from matrix multiplication, which combines values across an axis.


<!-- publication:2026-11-20 -->

## 2026-11-20

Source note: [2026-11-20](articles/2026-11-20-eigenvalues-data-directions-trustworthy-profiles.md).

### Eigenspace

The null space of $A-\lambda I$ for a given eigenvalue $\lambda$. It includes the zero vector and every eigenvector associated with that eigenvalue, so it is a subspace rather than a set containing only eigenvectors.

### Diagonalization

A representation $P^{-1}AP=\Lambda$ in which $P$ is invertible and $\Lambda$ is diagonal. It exists exactly when the matrix has a full set of linearly independent eigenvectors.

### Similarity

Two square matrices are similar when one can be written as $P^{-1}AP$ for an invertible matrix $P$. Similar matrices have the same characteristic polynomial and eigenvalues, though equal eigenvalues alone do not imply similarity.


<!-- publication:2026-11-23 -->

## 2026-11-23

Source note: [2026-11-23](articles/2026-11-23-inner-products-geometry-data.md).

### Inner product

A scalar-valued pairing of two vectors that obeys linearity, symmetry in real spaces or conjugate symmetry in complex spaces, and positive definiteness. It generalizes the dot product and supplies the structure needed to define lengths, angles, and orthogonality.

### Induced norm

The length defined from an inner product by $\|x\|=\sqrt{\langle x,x\rangle}$. It measures vector magnitude and satisfies the norm axioms, including the triangle inequality.

### Orthogonality

A relation between vectors $x$ and $y$ for which $\langle x,y\rangle=0$. In Euclidean space this corresponds to perpendicular directions; in more general spaces it means their inner product is zero and does not, by itself, imply linear independence.

### Orthogonal projection

The component of a vector lying along a specified direction or subspace, chosen so that the residual is orthogonal to that target. For a unit vector $u$, projection of $v$ onto its span is $\langle v,u\rangle u$ under the linear-first convention.

### Cauchy–Schwarz inequality

The bound $|\langle x,y\rangle|\leq\|x\|\|y\|$. It constrains how large an inner product can be relative to vector lengths and is central to proving norm and angle properties.

### Parallelogram identity

The equation $\|x+y\|^2+\|x-y\|^2=2\|x\|^2+2\|y\|^2$. Every inner-product norm satisfies it, and in real normed spaces it characterizes norms that arise from an inner product.

### Orthonormal set

A collection of vectors that are pairwise orthogonal and each have norm one. Coordinates and projection coefficients in an orthonormal set are especially simple because each vector’s squared norm is one.

### Cauchy sequence

A sequence whose terms become arbitrarily close to one another as the indices grow. Completeness asks whether every such sequence converges to a point that belongs to the space.

### Hilbert space

A complete inner-product space, meaning it has an inner product and every Cauchy sequence converges within the space. Hilbert spaces extend familiar geometric reasoning to settings such as spaces of functions.


<!-- publication:2026-11-24 -->

## 2026-11-24

Source note: [2026-11-24](articles/2026-11-24-regression-line-summary-not-story.md).

### Simple linear regression

A model that describes the mean relationship between one predictor and one outcome with a straight line. Its fitted equation has an intercept and a slope, and least squares commonly chooses coefficients by minimizing the sum of squared residuals.

### Predictor

The variable used as an input to describe or predict an outcome in a model. Calling a variable a predictor does not mean it causes the outcome, and its interpretation depends on the study design and the units in which it is measured.

### Outcome

The response or dependent variable whose observed values a model seeks to describe or predict. In a regression equation it is often denoted by y, while x denotes the predictor.

### Slope

The coefficient that gives the fitted change in outcome for a one-unit increase in predictor. Its units are outcome units per predictor unit, and its meaning is limited to the model, data, and range under consideration.

### Intercept

The fitted outcome value at a predictor value of zero. It is part of the line's mathematical definition, but it may have little practical meaning when zero is outside the observed or scientifically relevant predictor range.

### Least squares

A coefficient-fitting method that minimizes the sum of squared differences between observed outcomes and fitted outcomes. Squaring prevents positive and negative errors from canceling and gives larger residuals greater influence.

### Coefficient of determination

Often written as R-squared, this statistic describes the proportion of outcome variation around its mean accounted for by a fitted model under a common squared-error definition. It is not a test of causality, assumptions, or future predictive accuracy.

### Homoscedasticity

The condition that the variance of model errors is approximately constant across predictor values or fitted values. A funnel-shaped residual pattern can signal changing variance, which can affect standard inference procedures.


<!-- publication:2026-11-25 -->

## 2026-11-25

Source note: [2026-11-25](articles/2026-11-25-tuning-boosted-trees-without-fooling-yourself.md).

### Boosting

An ensemble-learning approach that builds a sequence of models, with later models directed toward improving the current ensemble's errors. In tree boosting, the final prediction combines contributions from multiple trees. The sequence can fit complex patterns, so its flexibility must be controlled and evaluated on data not used to fit each model.

### Learning rate (eta)

A shrinkage factor that scales the contribution of each new boosting step. A smaller learning rate makes updates more gradual and commonly requires more boosting rounds. Its effect should be evaluated alongside the number of rounds, since comparing learning rates with mismatched training opportunities can be misleading.

### Boosting rounds

The number of sequential boosting steps, often exposed as `n_estimators` or `nrounds`. In tree boosting, each round typically adds a tree to the ensemble. More rounds increase computation, and a small learning rate often calls for more rounds, but additional rounds do not guarantee better validation performance.

### Maximum tree depth

A limit on how many successive decision levels a tree can contain. Greater depth permits more complex rules and interactions, but can also make a tree more able to fit noise. Shallow trees are a common restraint in boosting, not a universal guarantee against overfitting.

### Cross-validation

A procedure that repeatedly trains a model on part of the data and evaluates it on a held-out fold, so each fold is used for validation in turn. It helps compare model configurations, but its results are estimates that depend on the split design and sample. It is not a guarantee of future performance.

### Overfitting

A model's failure to generalize well because it has learned idiosyncrasies of its training data rather than only patterns that persist in new observations. Model complexity, noisy data, and repeated tuning can contribute. Validation and test data help detect it, provided those data remain separated from fitting and selection.

### Subsampling

Using a fraction of records or predictors when fitting trees. In XGBoost, `subsample` controls the fraction of records sampled without replacement, while `colsample_bytree` controls the fraction of predictors used for a tree. Fractions below 1.0 can add variation and help limit overfitting.

### Regularization

A method for discouraging unnecessarily complex model fits by adding a penalty. XGBoost exposes parameters such as `reg_lambda` and `reg_alpha` in Python to control regularization. Defaults can differ by language interface, so reproducible work should record the implementation and parameter values actually used.

### Data leakage

The unintended use of information from validation or test observations during model fitting or selection. It can make evaluation scores overly optimistic. Preprocessing that learns from the full dataset before splitting is one possible source; fit such steps using only each training fold.


<!-- publication:2026-11-26 -->

## 2026-11-26

Source note: [2026-11-26](articles/2026-11-26-pca-correlated-signals.md).

### Principal component analysis (PCA)

A linear transformation that represents centered observations along orthogonal directions ordered by variance. PCA can reduce coordinate count when later directions carry little variance, but it does not know which directions are scientifically or operationally important.

### Principal component score

The coordinate obtained by projecting an observation onto a principal direction. A collection of scores provides a lower-dimensional representation when only a selected subset of components is retained.

### Low-rank reconstruction

An approximation formed by projecting observations onto a selected subspace and mapping them back to the original coordinates. Retaining leading PCA directions minimizes squared reconstruction error among subspaces of the same rank for the centered training data.

### Signal subspace

A lower-dimensional set of directions intended to contain the meaningful signal variation. PCA can estimate such a subspace from data, but it cannot identify signal versus noise without assumptions or external validation.

### Non-stationarity

A change in a process's statistical behavior over time, such as changing mean, variance, or covariance. A basis learned from one period may fit another period poorly when the process is non-stationary.

### Feature selection

The process of choosing a subset of candidate variables or derived features for a model. When labels guide the choice, selection must occur within training data to avoid leaking test-set information into evaluation.


<!-- publication:2026-11-27 -->

## 2026-11-27

Source note: [2026-11-27](articles/2026-11-27-graphs-to-vectors-embeddings.md).

### Graph embedding

A mapping from a graph object, such as a node, edge, or entire graph, to a vector in a lower-dimensional space. The vector is designed to retain selected information from the graph, but it is not a lossless copy. Which characteristics survive depends on the method, training data, and objective.

### Transductive

A learning approach that operates on the supplied set of observations and does not inherently provide a learned rule for representing unseen observations. In the discussed comparison, Node2Vec is transductive, so incorporating new nodes requires recomputing the representation.

### Inductive

A learning approach that learns a procedure which can be applied to new observations, provided their inputs meet the model's requirements. GraphSAGE is presented as inductive because it can compute representations for unseen nodes from learned neighborhood aggregation and available node information.

### Positional embedding

A node representation that tends to encode where a node sits relative to other nodes in the graph. Nodes close in graph distance may be close in embedding space. This differs from emphasizing similar neighborhood patterns, and the tendency is not a guarantee for every algorithm.

### Structural embedding

A representation that emphasizes the pattern or composition of a node's neighborhood. Nodes in different parts of a graph can therefore have similar representations when their local structures are alike, even if they are not close in graph distance.

### Random walk

A sequence generated by moving from a starting node through graph edges according to specified transition probabilities. Walk-based embedding methods use collections of these sequences as contextual training material, so sampling choices influence the information available to learn.

### Skip-gram

A training objective that learns vectors by predicting context items associated with an input item. In graph applications such as Node2Vec, nodes encountered near one another in sampled walks can play the roles of input and context.

### Node2Vec

A transductive graph embedding approach that samples biased random walks and learns node vectors from walk contexts. Its return parameter p and in-out parameter q influence walk transitions, which changes sampled context and can affect what graph information the vectors capture.

### GraphSAGE

An inductive graph representation approach that learns to construct node embeddings using information aggregated from neighborhoods. It can use node properties as well as graph structure, and can represent unseen nodes when the required inputs and neighborhood information are available.


<!-- publication:2026-11-30 -->

## 2026-11-30

Source note: [2026-11-30](articles/2026-11-30-dirichlet-multinomial-update.md).

### Dirichlet distribution

A probability distribution over vectors of nonnegative category probabilities that sum to one. Its positive parameter vector controls the distribution's center and concentration. It is a natural prior for a multinomial probability vector because multiplying its density by a multinomial likelihood preserves the same distribution family.

### Multinomial distribution

A distribution for counts across a fixed set of mutually exclusive categories in a fixed number of trials. It assumes each trial follows the same category probabilities and, in its usual form, trials are independent. The count vector sums to the total number of trials.

### Conjugate prior

A prior is conjugate to a likelihood when the posterior belongs to the same distribution family as the prior. Conjugacy can make updating algebraically convenient, as with a Dirichlet prior and multinomial data, but it does not guarantee that the model's assumptions suit a particular study.

### Probability simplex

The set of vectors whose components are nonnegative and sum to one. A categorical probability vector lives on this constrained space. The components cannot be chosen independently because increasing one probability changes how much probability remains for the others.

### Pseudo-count

An informal interpretation of a Dirichlet parameter as prior count-like weight for a category. Pseudo-counts are not necessarily observations that were actually collected. Their influence depends on the prior parameter values and on the amount and structure of the observed data.

### Posterior mean

The expected value of a parameter under its posterior distribution after conditioning on observed data and a model. For a Dirichlet distribution, component $i$ has mean $\alpha_i/\sum_j\alpha_j$. A posterior mean summarizes location, not the full uncertainty.

### Marginal distribution

The distribution of one component or parameter considered by itself, after accounting for the other components. Each component of a Dirichlet vector has a beta marginal. These separate marginals do not make the components independent.

### Beta distribution

A continuous distribution on the interval from zero to one, parameterized by two positive shape parameters. It can describe uncertainty about one probability. In a Dirichlet model, a component has a beta marginal whose second parameter is the sum of the other Dirichlet parameters.

### Posterior predictive probability

The probability assigned to a future observation after averaging over uncertainty in model parameters using the posterior. Under the categorical model with a Dirichlet posterior, the probability that the next observation is in category $i$ equals that component's posterior mean.


<!-- publication:2026-12-01 -->

## 2026-12-01

Source note: [2026-12-01](articles/2026-12-01-rows-rhythm-summaries-time-series-trustworthy-plots.md).

### Aggregation

A calculation that reduces multiple observations in a group to a summary, such as a sum, mean, minimum, or count. The chosen aggregation encodes the question being asked, so it must match the measurement and the intended interpretation.

### Pivot table

A summary arranged across one or more categorical dimensions, with values in cells calculated by an aggregation. Empty cells can mean that no records were observed for that combination, not that the measured value was zero.

### Cross-tabulation

A table that counts combinations of categorical variables. It can be normalized to show proportions instead of counts, but the resulting proportions describe the represented records and do not by themselves support causal or population-level conclusions.

### Row normalization

Dividing each count in a table row by that row's total. For a nonempty row, the resulting proportions sum to one and describe the composition within that row, making comparisons less dependent on differing row sizes.

### Resampling

Grouping time-indexed observations into a different time frequency, then applying an aggregation such as sum or mean. The interval boundaries and aggregation must suit the data's meaning and sampling schedule.

### Rolling window

A moving subset of observations used to calculate a statistic repeatedly along an ordered series. A fixed number of observations is not necessarily a fixed duration when timestamps are irregular.

### Forward fill

A missing-value rule that copies the most recent valid observation into later missing positions. It can be suitable for some persistent states, but it can imply false stability when applied to measurements that change over time.

### Missing observation

A value that was not recorded or is unavailable. It differs from a measured zero and from a group with no rows; conflating these states can distort summaries and visual interpretations.


<!-- publication:2026-12-02 -->

## 2026-12-02

Source note: [2026-12-02](articles/2026-12-02-from-csv-rows-to-reliable-numerical-pictures.md).

### NumPy array

A multidimensional container for values with a common data type. Its shape describes the number of elements along each axis, while metadata such as dtype and strides describe representation and access. Array operations let numerical code process collections of values as units rather than relying on a Python loop for every element.

### Vectorization

Expressing a computation over a collection of values as an array operation instead of explicitly iterating over individual elements in Python. Vectorized code can be concise and can delegate work to optimized low-level implementations, though it does not guarantee a speedup or determine whether the calculation is scientifically suitable.

### Dtype

The data type shared by elements in a homogeneous numerical array, such as an integer, floating-point, or complex type. Dtype affects representable values and arithmetic behavior. Inspecting it can reveal why a conversion loses fractions or why an operation produces a complex result.

### Stride

The byte step associated with an array axis when locating an element in memory. Together with shape and a data pointer, strides describe how indices map to storage. They can represent layouts such as row-major storage and allow some transformations to refer to existing data without copying it.

### View

An array object that presents data from an existing array, often with a different shape or stride pattern, without allocating an independent data buffer. Because a view may share memory with its source, modifying values through one object can affect the other.

### Row-major order

A memory layout in which the elements of each row are stored consecutively before moving to the next row. It is also called C order. In NumPy, layout affects strides and can matter when exchanging arrays with software that expects a particular memory convention.


<!-- publication:2026-12-28 -->

## 2026-12-28

Source note: [2026-12-28](articles/2026-12-28-geoplan-geometry-driving-planner.md).

### Geometric foundation model

A model designed to learn geometric structure from visual inputs, such as relationships across multiple images. In the supplied abstract, GeoPlan adapts VGGT-$\Omega$ and reuses its cross-frame processing and camera-pose prediction capabilities.

### Camera pose

A camera's position and orientation relative to a coordinate frame. Pose predictions across images can represent motion, but they require appropriate scale and frame interpretation before being treated as a practical vehicle trajectory.

### Trajectory

A sequence of positions, often associated with future times, describing intended or observed motion. A trajectory's meaning depends on its units, coordinate frame, timing, and whether it is a prediction or a reference.

### Learnable prompt

A trainable input representation adjusted during model training. GeoPlan's abstract describes prompts used as placeholders for future image frames, enabling the geometric model to predict corresponding camera poses.

### Scale recovery

The process of determining or restoring the magnitude of geometric estimates so their distances correspond to a meaningful scale. The abstract says GeoPlan uses scale recovery but does not specify its exact procedure.

### Coordinate transformation

A mathematical conversion of positions or vectors between reference frames, potentially involving translation and rotation. It is essential to interpreting camera-relative estimates as vehicle-relative or otherwise consistently referenced positions.

### Self-distillation

A training approach in which model outputs or related internal predictions provide guidance for learning. The abstract says GeoPlan uses reconstructions of future frames as privileged self-distillation, but the supplied summary does not state its loss formula.

### Open-loop evaluation

An evaluation setting where predictions are assessed against recorded outcomes without the tested policy changing the subsequent environment. It can measure prediction behavior, but does not alone establish interactive closed-loop performance.

### Closed-loop evaluation

An evaluation in which a planner's actions affect what happens next, commonly in a simulator or interactive system. It probes behavior over repeated decisions, though its conclusions depend on the fidelity and coverage of the evaluation environment.


<!-- publication:2026-12-30 -->

## 2026-12-30

Source note: [2026-12-30](articles/2026-12-30-make-motion-evidence-visible-4d-video.md).

### Vision-language model (VLM)

A model designed to work with visual inputs and language, such as answering a question about a video. In the paper’s described framework, the VLM receives organized motion observations alongside visual context to support reasoning about the question.

### 4D perception

Perception that represents a scene across three spatial dimensions and time. The abstract describes a frozen 4D perception model as a source of motion evidence, but does not specify its internal representation or implementation details.

### Query grounding

Connecting the objects or events mentioned in a question to relevant regions or entities in visual data. Here, the abstract says query grounding localizes relevant objects over time so subsequent tracking and motion measurements focus on what the question refers to.

### Point tracking

Following selected image points across video frames to establish which observations correspond over time. Tracking can provide a basis for describing movement, but correspondence errors, occlusion, and changes in appearance can make trajectories unreliable.

### Correspondence

An association between observations that are treated as the same point or object at different times. Reliable correspondences are essential for measuring change; a mistaken match can create a false jump or misleading trajectory.

### Camera motion

Movement or change of the camera viewpoint while a video is recorded. It can shift image locations independently of an object’s movement, so image-plane changes must be interpreted with the camera’s behavior in mind.

### Image-plane displacement

A change in an object's location measured in image coordinates, such as pixels between two frames. It is not automatically a real-world distance or speed, and its interpretation depends on frame timing, camera motion, and coordinate conventions.

### Macro average precision (macro AP)

An evaluation summary that averages average-precision values across classes or categories, giving each category equal weight in the macro average. The supplied abstract reports macro AP for CameraBench but does not describe its detailed evaluation protocol.


<!-- publication:2026-12-31 -->

## 2026-12-31

Source note: [2026-12-31](articles/2026-12-31-planning-enough-hits-conformal-inference.md).

### Hit

A candidate outcome that meets a success criterion specified for a screening task. The criterion should be defined before evaluating results, because changing it changes the count being studied.

### Success count

The number of candidates in a sequence or batch whose outcomes satisfy the hit criterion. Count inference asks what can be supported about this total, rather than treating each candidate prediction as the whole scientific question.

### A-Hit

The paper’s procedure for a target hit count. As described in the abstract, it identifies the first sequence length at which there is sufficient evidence that the sequence contains at least the target number of hits.

### B-Hit

The paper’s procedure for a fixed-size batch candidate sequence. It reports the largest integer count for which the data provide sufficient evidence that the batch contains at least that many hits.

### Conformal inference

A family of prediction-based methods that use calibration data to construct assessments with finite-sample properties under conditions such as exchangeability. The abstract uses conformal p-values to test nested claims about success counts.

### Calibration data

Labeled examples used to construct or calibrate a prediction-based procedure. Their relationship to the candidates under analysis matters; the paper abstract states that labeled calibration data are used, but does not prescribe a particular sampling protocol.

### Prediction score

A numeric quantity produced by a prediction method and used to rank or assess candidate outcomes. The paper abstract says its procedures use prediction scores, but does not specify a score formula.

### Nested hypotheses

A sequence of related claims where a stronger count claim implies weaker ones. For example, at least four hits implies at least three. Testing such claims makes a count-oriented summary possible.

### Exchangeability

A condition that, informally, treats relevant observations as symmetrically arranged for the purpose of inference. The paper abstract states its finite-sample overstatement control under exchangeability; this should not be assumed automatically when populations or conditions change.
