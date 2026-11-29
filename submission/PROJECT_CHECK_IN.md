# Exoplanet Research Project Check-In

Drew Thomas | ASTR/PHSC 12600 | Professor Buzasi

November 20 check-in | Progress through November 17, 2026

## Research and initial tests

I began by reading about Box Least Squares and Kepler's procedures for checking possible planets. I learned that repeating dips can also come from eclipsing stars or instrument problems. I asked ChatGPT to reproduce a basic Box Least Squares transit search in Python using public Kepler brightness measurements.

To verify its output, I checked whether real data had loaded and compared the results with known signals. The first simulation used an easy, narrow search range, and the initial download of real observations failed. Another official download route eventually worked, but broader tests recovered only three of six intended planet periods, and the binary warning flagged none of the six controls. These checks showed that the original approach was too difficult to make reliable within this project.

## Revised design and progress

As these limitations became clear, I asked ChatGPT to suggest experiments that were feasible within its coding and data-handling limitations. I used its suggestions as a starting point, then manually fine-tuned and adjusted the design. The random-forest comparison was already in my proposal, but I made it the main focus because it could use measurements NASA had already calculated.

The model combines 120 decision trees using four measurements: orbital period, transit duration, dip depth, and signal-to-noise ratio. Each tree learns rules from labeled examples, and their predictions are averaged. Training, validation, and test groups contain different stars. Both the forest and a simple signal-strength rule use cutoffs selected on validation data, aiming to retain 90% of candidate labels before testing on separate stars.

ChatGPT wrote the code to load and clean the catalog, train the model, calculate results, and make plots. It also helped debug the code and draft explanations. On 1,619 test signals, the forest matched NASA's historical labels 81.6% of the time, compared with 52.3% for the simple rule. It accepted fewer false positives but missed 32 additional candidate-labeled signals. These results compare historical screening decisions; they do not establish new planet discoveries.

## Remaining work

The main experiment and report draft are complete. I still need to check the numbers and citations, finish the figures and formatting, and complete the checklist and GitHub review instructions. I will make the course connections and model limitations clear. With working code and saved results, I am confident I can finish these materials by December 11.

[Code and recorded results](https://github.com/DrewThomas09/ASTR_FInal_Project)

