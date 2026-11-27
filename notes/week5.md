# Week 5 — detection

Started: November 9 2026

## What I built
monitoring detector that simulates a DCS with an alarm that latchs after consecutive exceedences. False alaram rate set to 1 per day while scanning 
8 tags and any of the 8 tags can trigger an alarm on 2 minute logging interval.


## What broke, and what fixed it
Everything. I had to learn most of the python and math from scratch invluding 
input parameters and how to turn an UCL and LCL into a single scaler. Do not
pad or drop the first w-1 steps. Persistence does not have edge effects as a result of a steady state start with drift baked in. Sample 0, at time = 0, is a valid starting point for faults. Do not run the the detector on a whole csv as one array, the detector runs on earch run_id seperately. A missiing or frozen sample would need a rule inside a streak, i did not add one because our data is continuous but in a real plant this would have to have a rule. I had the latch trigger right on onset, allowing the latch to trigger at "onset + (w -1)" samples simulates a real plant with an operator. Did not fully understand statistic window and how and when to corretly align data with loop. Our data did not need to be aligned within the loop as the time index is conistent through all data sets.
Evaluate_run reported 1 false alarm on train, the cause was improper indentation on a the tag loop and only qc_cmd was evaluated, after fix false alarms went from 1 to 5. Learned to always do a small data test case before running on large data sets. Ran the PCA on the actual test data instead of validation data sets to set T2 and Q by mistake. I decided to generate brand new normal and fault test data sets from new seeds. The old test was renamed to dev_test, dev_test_truth and will be used to refine the T2 and Q chosen from the validation "in sample" data. 


## What I did not understand at first
how to pass csv files and run_ID into a function. How to evaulate individual tags. how to setup the UCL and LCL into a single scaler for the univarate dector. How to pass the entire
8 tags into an evaluation where any tag can trigger alarm and that would latch the entire run. how to properly code the decomnposition of the data set and calculate T2 and Q. How to properly choose w and k on validation data for the PCA detector

## Decisions I made, and why
Data set consisting of 14 days of data with 2 minute logging and the  2 hour warmup from steady state removed. An overall alpha of 1/720 corresponding to 1 exceedence per day. A total of 20 runs x 14 days = 280 total days or 201,620 samples, this gives enough samples for chossing w,k, T2 and Q. Persistence (w) filters noise dominated tags (T,Ca) so they never latch but the drift doinated ones like qc, qc_cmd are not filtered out and every false alarm comes from them on validation data sets.
The Univariate baseline was built with no padding and no NaNs. Each per-sample |z| was passed to to alarms(), ran per run_id, and the counter written in the value > threshold form.
Each tag has its own exceedence streak with the same threshold. Alarm activates only when any one tag exceeds threshold for w samples in a row and latchs the whole run. 
For the univaraiate detector, a  w=4 caused  3/20 latched validation runs and using a higher w had diminishing returns on detection and would also increase the detection delay which might possibly miss short faults. 
The 8 latched arrays are combined with a logical OR gate which switches on at the earliest latch time so the combined array is still latched. The On-delay condition is satisfied through persistence. 
Latching simulates alarm staying on until operator acknowledges it. In a real DCS, the limits are usually set from operating experience or equipment ratings not statistics. A bonferroni-corrected baseline is already better than a typic DCS in plant settiings 
The PCA has to be better through using relationships between tags, not just from tighter threshold limits. 

5. **Alarm logic.** 
Univariate: Require same-tag persistance w = 4, any tag latches all 8 arrays, with 
threshold = Zcrit = 3.7546. The persistance was tuned on validation data.
PCA: Detector was fit on training data and the T2 and Q were tunned using validation data. This tunning was done using "in sample" data. The refinment came from using secondary test data.

7. **Metrics: detection rate, false alarm rate, detection delay.** 
Univaraiate:
False alarm rate: 3/20 validation (non-faulted) data runs latched at a persistance of w =4 which corresponds to a wilson 95% interval of 0.15
detection: latch at onset (after percistance)
detection delay: (w-1)x2 = (4-1) x 2 = 3x2= 6 minutes
tag_whitelist = ["T", "Tc", "Ca", "qc", "T0", "Ca0", "Tc_in", "qc_cmd"]

PCA:
False alarm rate: 2/20 validation (non-faulted) data runs latched at a persistance of w = 4 and componenet count of k = 4
detection: latch at onset (after persistance), T2 and Q tunned on insample validation data
detection delay: (w-1)x2 = 6 minutes
tag_whitelist = ["T", "Tc", "Ca", "qc", "T0", "Ca0", "Tc_in", "qc_cmd"]


<!-- Every arbitrary-looking choice needs its reason recorded NOW, while
     you still have it. "Why 400 K?" is only answerable in week 6 if you
     wrote it down in week 3. -->

## Interview gate — answered out loud, no notes

- [ ] Explain T-squared and Q to someone non-technical. What is each for?
     ## T-squared shows how unusal the sample is within the patterns the PCA was trained on
     ## Q shows how much of the sample the PCA cannot explain within its trained patterns. Sometimes called the PCA's prediction error
- [ ] Why is accuracy not in your results table?
     ## Accuracy is meaningless on standardized data. The dector only measures how unusal the sample is within its training patterns
- [ ] Your false alarm rate is X%. How confident are you in that number,
      and what would make you more confident?

## Results
====================================================================================================
## Univariate Model:

The following validation runs latched at w = 4 and why:

Table 1.1  below shows the qc and qc_cmd trajectories of validation runs 26, 30 and 38 around their latch samples and the value at latch. Table 1.2 whos how qc and Tc move togther while T and Tc_in stay quiet.

Table 1.1
=========
run|	Tag	         |Latch sample (day) | Value at latch |
---|---------------|-------------------|----------------|
26 |	qc and qc_cmd |1302 (day 1.8)     |156.5 / 151.9   |
30 |	qc and qc_cmd |3146–3149 (day 4.4)|152.8 / 152.3   |
38 |	qc and qc_cmd |2120–2125 (day 2.9)|152.8 / 151.5   |

Table 1.2
=========

run|	qc   |Tc   |T0   |Ca0 |Tc_in|	T   |
---|------|-----|-----|----|-----|-----|
26 |	+3.6	|−3.0 |+1.7 |+1.5|+1.0 |	0.0 |
30 |	+3.3	|−2.9 |+2.8 |+0.7|−0.1 |+0.8 |
38 |	+3.5	|−3.0 |+2.5 |+0.7|+0.6 |+0.5 |




| Method | Detection rate | False alarms | Median delay |
|---|---|---|---|
| Univariate | | | |
| PCA | | | |

## Component count

## PCA
Thresholds set using validation data. "In sample" results on 20 validaton runs.
Usiing this data to pick w and k:

w    2  3  4  5  6  7
k                   
2   11  6  4  3  1  0
3   12  6  3  2  1  1
4    9  6  2  1  1  0
5    9  6  2  1  0  0
6    8  6  3  1  0  0
7    8  5  4  2  0  0

We pick k = 4 and w = 4 as provisonal choices for the secondary test data (dev_test). w = 4 is schosen to insure a fair comparison with the Univariate model (same on-delay of 6 minutes). K=4 is chosen as to insure proper eigenvalue (lamda) slicing at the unstable region (between k =3 and k = 4) which are both around 1 and k = 4 keeps both of them in T2. k = 5 has an eigenvalue at around half of k = 4 and would also be a good choice because the next 3 eigenvalues are close to zero and we don't want those in T2. 
Using 20 validation runs with w = 4: 
At k = 4, the PCA has 2/20 false alarms and a Wilson 95 % interval of about 3–30 %.
At k = 5, the PCA has 3/20 false alarms and a Wilson 95% interval of about 5–36 %
The detector cannot tell apart k = 4,5 or 6.


## Sanity checks passed

- [ ] All components retained gives ~zero residual Q
- [ ] Loadings orthonormal
- [ ] Thresholds fitted on validation ONLY
     ## Yes, with a mistake on the PCA detector. A new test data set was created to test the PCA dector properly

## Time spent

| Day | Hours | On what   |
|-----|-------|-----------|  
| Mon |   4   |univariate |
| Tue |   4   |math       |
| Wed |   4   |code       |
| Thu |   4   |analysis   |
| Fri |      |            |
| Sat |      |            |
| Sun |      |            |
| Mon |      |            |
| Tue |      |            |
| Wed |      |            |
| Thu |      |            |
| Fri |      |            |
| Sat |      |            |
