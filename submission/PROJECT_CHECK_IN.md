# Exoplanet Research Project Check-In

Drew Thomas | ASTR/PHSC 12600 | Professor Buzasi

November 20 check-in | Progress through November 17, 2026

## Change in direction

My first goal was to find possible exoplanets directly from Kepler brightness measurements. The code recovered a known planet's period, but reliably separating planets from eclipsing stars and instrumental problems proved too difficult within this project. I therefore made the random-forest comparison the main focus instead. This was already part of my proposal, but using NASA's existing measurements made the question more manageable.

## Random-forest design and ChatGPT's role

The experiment uses NASA's Kepler catalog, containing 8,054 signals labeled as planet candidates or false positives. The model uses four measurements NASA had already calculated: orbital period, transit duration, dip depth, and signal-to-noise ratio. A random forest combines 120 decision trees. Each tree learns rules about these measurements, and their predictions are averaged into a score for how closely a signal resembles the candidate-labeled examples.

The data were divided into training, validation, and test groups. Signals from the same star stayed together so that learning about a star during training could not make the test easier. I compared the forest with a simple rule that keeps signals above a signal-to-noise threshold. Both methods' cutoffs were chosen on validation data to aim for 90% candidate retention, then applied to separate test stars.

ChatGPT wrote the Python code to download and clean the catalog, separate the stars, train the model using scikit-learn, calculate the results, and produce graphs. It also wrote automated tests, helped debug errors, and helped explain the methods and draft the report. The trained random forest produced the predictions from NASA's measurements.

On 1,619 test signals, the forest matched NASA's historical labels 81.6% of the time, compared with 52.3% for the simple rule. It accepted 506 fewer false-positive-labeled signals but rejected 32 additional candidate-labeled signals. This showed a trade-off between reducing false positives and retaining possible planets. The labels are historical screening decisions, so these results do not establish new planet discoveries.

## Remaining work

The main code, results, and report draft are in place. I still need to check the numerical claims and citations, explain the trade-offs clearly, finish the figures and formatting, and complete the required checklist. I will connect the model's measurements to the course material and provide GitHub instructions for reviewing the code. With the main experiment completed, I am confident I can finish these materials by December 11.

[Code and recorded results](https://github.com/DrewThomas09/ASTR_FInal_Project)

