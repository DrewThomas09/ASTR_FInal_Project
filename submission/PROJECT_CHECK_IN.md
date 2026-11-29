# Exoplanet Research Project Check-In

Drew Thomas | ASTR/PHSC 12600 | Professor Buzasi

November 20 check-in | Progress through November 17, 2026

## Work completed

My original proposal asked whether AI could help reproduce established methods for finding possible exoplanets. I have now built a Python program using Astropy's Box Least Squares method to search NASA Kepler observations for repeating dips in starlight. The program reads the data, removes unusable measurements, reduces slow brightness changes, and searches for possible orbital periods.

After testing the program on artificial signals, I applied it to real observations. For Kepler-69 b, it recovered a period of 13.713343 days, compared with the published 13.722368 days, a difference of about 0.066%. Broader testing recovered the intended period in three of six known planet systems. The simple warning for eclipsing binaries missed all six usable binary controls, showing that finding a repeating dip does not establish that a planet caused it.

I also completed the separate machine-learning comparison proposed at the start. Using NASA's catalog measurements, a random forest matched historical candidate and false-positive labels in 81.6% of 1,619 test signals, compared with 52.3% for a simple signal-strength rule. Stars used for training were kept separate from those used for testing. The forest rejected more false-positive labels but also missed more candidate labels. These results measure agreement with historical screening decisions, rather than independently confirmed planet identities.

## Significant changes from the proposal

The original transit search and classifier remain the main components, but I added tests after examining their failures. I tested whether periods measured in one observing segment could predict dips in later observations. I also tested a correction for telescope motion in TESS measurements of the center of a star's light. A local movement measure decreased for 44 of 56 stars, but follow-up checks did not establish better identification of the star causing a dip. These additions let me examine whether apparently better measurements actually improved the scientific interpretation.

## Remaining work

The main programs, results, and paper draft are in place. I still need to verify the reported numbers and citations, check figures and captions, complete the required project checklist, and finish the formatting. I will also provide GitHub instructions for reviewing the code and recorded results. The write-up connects Lesson 2's flux measurements, Lesson 3's repeated-event timing, Lesson 6's orbital motion, and the laboratory material on uncertainty. With the main experiments completed, I am confident I can finish checking and preparing these materials by December 11.

Generative AI assisted with coding, debugging, analysis, and writing.

[Code and recorded results](https://github.com/DrewThomas09/ASTR_FInal_Project)

