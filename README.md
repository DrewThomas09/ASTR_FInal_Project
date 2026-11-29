# Random Forest Screening of Kepler Signals

This repository contains Python code and recorded results for a comparison of a random forest with a simple signal-to-noise rule. The main program is [ml_screening.py](ml_screening.py). It uses measurements from NASA's historical Kepler DR25 catalog to predict candidate and false-positive labels.

## Start here

1. Read the [recorded classifier results](REAL_NASA_DR25_RESULTS_2026_11_06.md).
2. Open [ml_screening.py](ml_screening.py) and follow load_data, split_by_star, experiment, cutoff, and metrics.
3. Use [CODE_REVIEW.md](CODE_REVIEW.md) for checks, execution commands, and supporting experiments.

## Random-forest design

- **Inputs:** orbital period, transit duration, transit depth, and fitted signal-to-noise ratio. Labels and star identifiers are excluded from model inputs.
- **Partitions:** training, validation, and test groups contain different stars. Multiple signals from one star remain in the same group.
- **Preprocessing:** the four inputs are transformed with log1p; missing values are filled using medians learned from the training group.
- **Model:** 120 decision trees, maximum depth 9, minimum 3 samples per leaf, and a fixed random seed.
- **Decision thresholds:** each method's threshold is selected using validation data to retain at least 90% of candidate labels. The thresholds are then evaluated on the test stars.

## Recorded test results

The test set contains 1,619 signals: 851 candidate-labeled records and 768 false-positive-labeled records.

| Measure | Signal-to-noise rule | Random forest |
| --- | ---: | ---: |
| Candidate-labeled records retained | 774 | 742 |
| False-positive-labeled records retained | 695 | 189 |
| Agreement with historical labels | 52.32% | 81.59% |
| Candidate-label recall | 90.95% | 87.19% |

The forest retained 506 fewer false-positive-labeled records and missed 32 additional candidate-labeled records. These are comparisons with historical screening labels; they do not establish new planet discoveries. The inputs come from NASA's catalog, independently of this repository's transit-search code. See the [original result record](REAL_NASA_DR25_RESULTS_2026_11_06.md) for the full confusion counts and data provenance.

## Run the classifier

Use Python 3.11 to match the original workflows. From the source-code directory:

```text
python -m venv .venv
```

Activate the environment with `source .venv/bin/activate` on macOS or Linux, or `.venv\Scripts\activate.bat` in Windows Command Prompt. Then run:

```text
python -m pip install -r requirements.txt
python -m pytest -q tests/test_project.py tests/test_kepler_fits_io.py
python ml_screening.py --download --output results/review_ml
```

The tests use synthetic or temporary local inputs. The classifier command downloads the NASA catalog if data/kepler_dr25.csv is absent and writes comparison.csv, metrics.json, and plots to results/review_ml. NASA access is required for the download. Package versions are specified as ranges, so a new environment or different catalog can produce different results.

## Supporting code and results

| Experiment | Code | Recorded evidence |
| --- | --- | --- |
| Extended classifier checks | [dr25_paired_statistical_validation.py](dr25_paired_statistical_validation.py) | [Three-model comparison](VERIFIED_DR25_PAIRED_SIGNIFICANCE_2026_11_08.md) |
| Candidate review thresholds | [dr25_period_aware_recall_experiment.py](dr25_period_aware_recall_experiment.py) | [Period-based threshold results](VERIFIED_DR25_PERIOD_AWARE_THRESHOLD_NEGATIVE_2026_11_08.md) |
| Initial transit search | [real_kepler_lightcurve.py](real_kepler_lightcurve.py), [real_external_cohort.py](real_external_cohort.py), [iterative_bls.py](iterative_bls.py) | [Cohort validation](FROZEN_REAL_13STAR_VALIDATION_RESULTS.md) |
| Kepler-69 b timing | [nov25_multiq_ephemeris.py](nov25_multiq_ephemeris.py) | [Results](NOV25_MULTIQ_EPHEMERIS_VERIFIED_RESULTS.md), [comparison table](nov25_multiq_verified_quarter_comparison.csv) |
| Timing across 13 systems | [nov25_multiq_cohort.py](nov25_multiq_cohort.py) | [Results](NOV25_MULTIQ_COHORT_VERIFIED_RESULTS.md), [complete rows](nov25_multiq_cohort_verified_rows.csv) |
| Controlled pointing simulation | [nov25_controlled_pointing_simulation.py](nov25_controlled_pointing_simulation.py) | [Results](NOV25_CONTROLLED_POINTING_SIMULATION_RESULTS.md), [table](nov25_pointing_results.csv) |

The dated research records retain failed, unsuccessful, and unavailable cases as well as successful results. ChatGPT assisted with implementation, debugging, and analysis. [AI_USE_LOG.md](AI_USE_LOG.md) records that technical assistance.
