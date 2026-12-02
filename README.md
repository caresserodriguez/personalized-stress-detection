# Personalized Stress Detection from Wrist EDA

Comparing each person to their own calm baseline cut false alarms from 35% to 4% on the WESAD dataset, with no loss in recall, given a short calm reference period.

**[View the interactive results dashboard](https://caresserodriguez.github.io/personalized-stress-detection/dashboard/)**

## Why I built this

People's resting physiology varies a lot. In this dataset, resting skin conductance differs about 40-fold between individuals, so a single threshold for everyone struggles. I wanted to test whether a detector that learns each person's own baseline does better, and how much calibration it needs.

## Data

This project uses **WESAD** (Wearable Stress and Affect Detection), a public research dataset:

- 15 participants (S2 to S17) recorded during a baseline, a stress task, and other conditions
- Wrist sensor (Empatica E4) and chest sensor (RespiBAN) signals
- **This project uses only the wrist electrodermal activity (EDA) signal, sampled at 4 Hz,** and only the baseline and stress labels

**The data is not included in this repository.** WESAD is licensed for scientific, non-commercial use with credit, so you need to download it yourself from the authors and place it here:

    data/WESAD/S2/S2.pkl
    data/WESAD/S3/S3.pkl
    ...

**Citation:**
Philip Schmidt, Attila Reiss, Robert Duerichen, Claus Marberger, and Kristof Van Laerhoven. 2018. Introducing WESAD, a multimodal dataset for Wearable Stress and Affect Detection. In *2018 International Conference on Multimodal Interaction (ICMI '18)*, October 16-20, 2018, Boulder, CO, USA. ACM, New York, NY, USA, 9 pages. https://doi.org/10.1145/3242969.3242985

## Method

**Signal and windows.** I used the wrist EDA signal (4 Hz) and cut each recording into non-overlapping 60-second windows. I kept only windows with a single label, either baseline or stress. The feature for each window is the mean EDA.

**Two methods, compared on identical windows:**

- **Method A: one rule for everyone.** Stress is predicted when a window's mean EDA is above a single threshold, the same for every person.
- **Method B: compare to your own baseline.** For each person, I take a short calm reference period and divide every window's EDA by their own calm level. Stress is predicted when this ratio is above a single threshold.

**Reference period.** For Method B, I skip the first 5 baseline windows (5 minutes), because EDA is still settling at the start of a recording, and use the next 5 windows as the reference. The first 10 baseline windows are excluded from scoring for both methods, so both are tested on exactly the same windows.

**Evaluation: leave-one-subject-out.** For each of the 15 people in turn, the threshold is learned from the other 14 and tested on the person who was left out. This measures how well the method works for someone it has never seen. Thresholds are chosen to balance catching stress against avoiding false alarms.

**Metrics.** Precision, recall, F1, and false alarm rate (the share of calm windows wrongly flagged as stress).

## Results

![Method A vs Method B](figures/method_comparison.png)

*Leave-one-subject-out results on WESAD (15 people, wrist EDA only, 60-second windows). Comparing each person to their own calm baseline cut false alarms from 35% to 4% with no loss in recall.*

| Method | Precision | Recall | F1 | False alarm rate |
|---|---|---|---|---|
| A: one rule for everyone | 0.73 | 0.84 | 0.78 | 0.35 |
| B: compared to own baseline | 0.96 | 0.85 | 0.90 | 0.04 |

Method B improves F1 from 0.78 to 0.90. Nearly all of the gain comes from fewer false alarms, since recall barely changes. Method A tends to flag every window as stress for people with high resting EDA, and misses most stress windows for people with low resting EDA. Method B fixes most of those cases.

Note that Method B uses a reference period known to be calm. A real device would need a way to find one.

## Where it fails

Method B works for most people, but not everyone. Blue dots are calm windows and red dots are stress windows.

![Failure cases: S11, S15, S17](figures/failure_cases.png)

- **S17 (recall 0.00):** EDA falls instead of rising under stress, so the stress windows look the same as the end of the baseline. A detector based only on EDA can't catch this person. I didn't investigate the cause, which could be physiology, sensor contact, or habituation.
- **S11 (recall 0.27):** the baseline was still falling when the reference was taken, which overestimates their calm level. Their first stress windows sit near 1.0 and only rise late in the recording.
- **S15 (false alarm rate 0.56):** detection was perfect (stress windows at about 3.7 to 5.6 times their calm level), but the learned threshold was only 1.13 when this person was left out. Their calm windows drift up to about 1.2, which is consistent with the false alarms.

**What this suggests:** a single threshold is a compromise between strong and weak responders. Possible improvements include adding heart rate and HRV, using longer or later reference periods, and fitting thresholds per person.

## Limitations

- **Small, controlled sample.** 15 people, recorded in a lab with one stress task. Results may not carry over to everyday life.
- **Known-calm reference.** I used the dataset's labels to find each person's calm period. A real device would have to find one on its own.
- **Only two states.** I compared baseline and stress, and left out amusement and meditation. In real life, exercise, heat, caffeine and excitement also raise EDA and could look like stress.
- **One signal.** I used wrist EDA only, with no heart rate, HRV, or movement data.
- **No separate test set.** The reference settings (how many minutes to skip and use) were explored on the same 15 people used for the results, so the numbers may be slightly optimistic. I didn't compute confidence intervals.
- **Not a medical tool.** This is a research prototype and was not validated for diagnosis or clinical use.

## How to run

    git clone https://github.com/caresserodriguez/personalized-stress-detection.git
    cd personalized-stress-detection
    python3 -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    jupyter lab

Then download WESAD (see **Data** above), place it in `data/WESAD/`, open `01_explore_wesad.ipynb`, and run the cells from top to bottom.

## Credits

Data: WESAD, by Schmidt et al. (2018). See the citation in the **Data** section, and please cite the authors if you use the dataset.

Author: Caresse Rodriguez