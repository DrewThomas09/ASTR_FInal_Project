# Reviewing the Random-Forest Code

## 1. Inspect the main experiment

Start with [ml_screening.py](ml_screening.py) and [the recorded DR25 results](REAL_NASA_DR25_RESULTS_2026_11_06.md).

1. **load_data** reads NASA's q1_q17_dr25_koi table, selects candidate and false-positive labels, removes duplicate signal identifiers, and marks invalid feature values as missing.
2. **split_by_star** separates stars into training, validation, and test groups. Its assertions check for shared stars between groups and require both labels in each group.
3. **experiment** uses four catalog measurements: period, duration, depth, and fitted signal-to-noise ratio. It applies log1p, learns missing-value medians from training data, and trains a random forest with 120 trees, maximum depth 9, and minimum 3 samples per leaf.
4. **cutoff** selects each method's threshold using validation candidate labels. A 90% validation retention target does not guarantee 90% retention on test stars.
5. **metrics** records confusion counts, accuracy, recall, precision, and false-positive acceptance. The program saves the comparison table, metrics, and plots.

The test group has 851 candidate-labeled and 768 false-positive-labeled signals. The signal-strength rule gives TP=774, FN=77, FP=695, TN=73. The forest gives TP=742, FN=109, FP=189, TN=579. Accuracy is (TP + TN) / 1619, giving 52.32% and 81.59%, respectively. The forest accepts 506 fewer false-positive-labeled records but misses 32 additional candidate-labeled records.

These are historical NASA screening labels. The experiment does not identify confirmed planets or measure an independent benefit from using AI. ChatGPT assisted with coding, debugging, and analysis; the scientific methods are implemented with established Python libraries.

## 2. Check the software locally

Python 3.11 matches the original workflows. Run commands from the source directory.

```text
python -m venv .venv
```

Activate with `source .venv/bin/activate` on macOS or Linux, or `.venv\Scripts\activate.bat` in Windows Command Prompt. Then install dependencies and run the short offline checks:

```text
python -m pip install -r requirements.txt
python -m pytest -q tests/test_project.py tests/test_kepler_fits_io.py
```

The tests use simulated data and temporary FITS files. They test program behavior rather than astronomical accuracy.

```text
python ml_screening.py --download --output results/review_ml
```

This downloads data/kepler_dr25.csv if it is absent. The output folder contains comparison.csv, metrics.json, confusion_matrix.png, and screening_comparison.png. Alternatively, supply an existing catalog with --csv PATH. NASA access is required for downloading the catalog. The dependency ranges are not an exact environment lock, so reruns may differ if the input or package versions change.

## 3. Inspect related analyses

**Classifier robustness.** [dr25_paired_statistical_validation.py](dr25_paired_statistical_validation.py) adds logistic regression and repeated splits. Its [fixed protocol](DR25_STATISTICAL_VALIDATION_FROZEN_2026_11_08.json) checks the original input checksum. Read the [recorded comparison](VERIFIED_DR25_PAIRED_SIGNIFICANCE_2026_11_08.md) before rerunning. [dr25_period_aware_recall_experiment.py](dr25_period_aware_recall_experiment.py) studies a different threshold policy with a separate split; its counts must not be pooled with the main experiment.

**Initial transit search.** [real_kepler_lightcurve.py](real_kepler_lightcurve.py) loads and normalizes Kepler observations. [real_external_cohort.py](real_external_cohort.py) tests recovery across other systems. [iterative_bls.py](iterative_bls.py) searches after masking the strongest fitted signal. The initial artificial example's narrow search range is an easier check than the broader real-data cohort.

**Transit timing.** [nov25_multiq_ephemeris.py](nov25_multiq_ephemeris.py) compares a Quarter 8 fit with a Quarters 8–10 fit. Select window_mode = common_q8_duration and split = new_later_quarter in [the recorded table](nov25_multiq_verified_quarter_comparison.csv). The later-quarter results are 5/19 versus 19/19 positive windows and 0/4 versus 4/4 passing quarters. A positive window alone does not meet the full pass rule.

**Timing across systems.** [nov25_multiq_cohort.py](nov25_multiq_cohort.py) applies the comparison to a fixed 13-system sample. [The complete rows](nov25_multiq_cohort_verified_rows.csv) and [summary](nov25_multiq_cohort_verified_summary.json) preserve unsuccessful and unavailable cases. The paired planet result is 4/24 versus 12/24 quarters passing both the intended-period and timing criteria. These quarters are repeated observations of six stars.

**Pointing simulation.** [nov25_controlled_pointing_simulation.py](nov25_controlled_pointing_simulation.py) reuses the same 2,000 simulated events across twelve noise conditions. [The result table](nov25_pointing_results.csv) is separate from the real TESS observations. Running the simulation replaces its local output CSV, so preserve the archived copy before a new run.

## 4. Interpret results within their limits

Compare a new run with the archived evidence without silently replacing the original input, fixed protocols, or recorded results. A recurring brightness dip can arise from a planet or a binary star. A lower motion statistic does not by itself prove better source identification. The code and archived evidence support these specific comparisons, not a claim of new discoveries or superiority over NASA's full pipeline.
