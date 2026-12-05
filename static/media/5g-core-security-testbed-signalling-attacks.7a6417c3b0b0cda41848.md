A 5G core network is a set of software services. One of them, the AMF, accepts a phone's registration, another, the SMF, sets up its data session, and a database holds the subscriber keys. A flood of registrations, wrong keys, unknown identities or session requests loads these services, and operators watch counters and logs for it. I wanted to know how far simple anomaly detectors get on that job when they only ever see normal traffic, and I wanted a place where I could generate attacks safely. So I built one on my laptop.

This post covers the **5G Core Security Testbed**: how it is built, what the detectors found, and where the results are weak. The weak parts are a large share of it.

## The setup

The lab is Open5GS (the core) and UERANSIM (simulated phones and one radio station) in Docker, on a network marked internal, with 200 synthetic subscribers on a test network code (999/70) and images pinned by digest. Every traffic and attack command goes through one module that refuses any target outside the lab's address range, and the attack rates and counts are capped in code. Nothing touches a real network, SIM or radio.

Benign phones follow a seeded schedule of quiet, normal and busy periods. A separate attacker container runs five scripted attacks, each at a high and a low intensity:

- **A1 registration storm:** many phones register at once.
- **A2 bad-credential flood:** known identities with the wrong key, so authentication fails.
- **A3 unknown-subscriber flood:** identities that do not exist in the database.
- **A4 register/deregister churn:** phones that join and leave repeatedly.
- **A5 PDU-session flood:** a few phones that open many data sessions each.

Prometheus counters and event counts parsed from the core's logs are joined into 10-second windows. The script that starts an attack writes its start and end, which gives each window a label. Windows within 10 seconds of an attack's edge are labelled "boundary" and never scored.

I recorded 12 separate runs, two of normal traffic and ten of normal traffic with two attacks each, giving 1,964 windows. The split is by time and by whole run, never by shuffled windows, so the test set is five runs the detectors never saw: 564 normal windows and 63 attack windows.

## The detectors

Three detectors learn only what normal windows look like: IsolationForest, a One-Class SVM, and PCA reconstruction error (how badly a window is rebuilt from the main directions of normal behaviour). Two baselines need no learning: a fixed threshold on registration requests, and a rolling z-score against the previous 30 windows. This follows the standard idea of training on normal data and flagging what looks different, surveyed in [1].

Attacks are rare: each one is only about 2% of the windows it is scored against (9 to 15 attack windows among 564 normal ones), so I report precision-recall area (PR-AUC), where chance level equals that share, rather than plain accuracy or ROC area [2]. The alarm threshold for each attack is chosen on validation data that contains the other four attacks but never the one being tested, with at most 1% of normal validation windows allowed to alarm. Learned detectors were trained with three seeds.

## What came out

Mean PR-AUC over the five attacks: One-Class SVM 0.55, PCA 0.53, rolling z-score 0.46, fixed threshold 0.40, IsolationForest 0.35. Chance is 0.02.

- **Credential and identity floods were found well.** PCA reached 0.76 on bad credentials and 0.95 on unknown subscribers.
- **A plain threshold was close on those two** (0.67 and 0.73), and failed on the PDU-session flood (0.04), which barely changes the number of registrations. The rolling z-score did best there (0.51).
- **Quiet attacks were mostly missed.** Recall at the chosen thresholds was 0.77 to 0.88 for high-intensity attacks for every detector except the fixed threshold (0.54), and 0.08 to 0.49 for low-intensity ones. PCA was best on the quiet ones at 0.49.
- **No detector won everywhere.** IsolationForest was weakest overall.
- **Alarms came quickly when they came**, mostly within one or two windows.

## What this does not show

- **The test set is small.** There are 9 to 15 attack windows per attack, in two intervals each, so one window moves recall by 7 to 11 points. The ± in my tables covers training seeds only, not this. Differences under about 0.15 PR-AUC are not a ranking.
- **False alarms are high in absolute terms.** A 1% rate on 10-second windows is about 36 alarms an hour. Measured values at the chosen thresholds were 1 to 20 an hour, and an operator would need to combine alarms across windows, which I did not test.
- **It is a simulation.** The phones share one key and the traffic is scripted. Real networks have roaming, legitimate bursts and many vendors.
- **No adaptive attacker.** I did not test an attacker who shapes traffic to evade the detectors, and a recent paper on evaluating 5G core detectors points out that data that is independent over time, and the absence of adaptive attackers, are assumptions that rarely hold in practice [3]. My time-blocked splits address only the first.
- **A related dataset is not comparable.** 5G-NIDD is a public labelled dataset from a real 5G test network, covering denial-of-service and port-scan attacks captured as network traffic [4]; mine is counters and log events from the core, from a simulator, and much smaller. A CNN-based detector on simulated 5G flows has also been reported [5]; its data and task differ from mine too.

## Mistakes that taught me something

- **The radio simulator crashes under bursts.** One storm run recorded a dead lab, with every counter at zero, and a two-hour run lost its last 41 minutes the same way. I added a health check before and during each capture, started phones in small batches, let Docker restart the station, and dropped windows with no station attached so that "dead" cannot be read as "quiet".
- **My first attack was too easy.** One large storm was separated from normal traffic by any single counter. Adding low-intensity attacks mixed into normal traffic made the comparison honest.
- **Picking the best-F1 threshold with no alarm budget** made two detectors alarm on over half of all windows. A false-alarm budget fixed that.

## Reproducibility and disclosure

- **Setup.** The lab, five attacks, windows and labels, models and evaluation are in the repository; the saved dataset (version 1) and scores rebuild every table and chart without Docker. A new capture is not identical to an old one because real software timing differs, which is why windows and labels are saved.
- **Licences.** My code is MIT. Open5GS, UERANSIM, MongoDB, Prometheus and Grafana are pulled as images and not copied into the repository; their licences are listed in the README.
- **AI assistance.** The code, tests and drafts, including this post, were produced with Claude Code (Anthropic). I set the scope and chose what to publish. The tests and the evaluation checks were written and run by the assistant, so they are not an independent review. The mistakes are mine to own.

I am interested in **machine-learning-based monitoring for 5G and 6G core networks**, and would be glad to talk about how to evaluate it under realistic conditions.

The [live demo](https://5g-core-security-testbed.streamlit.app) replays saved captures in the browser, and the code, results and a written list of limitations are on [GitHub](https://github.com/Nathaniel47/5g-core-security-testbed). The free host may need about 30 seconds to wake up.

## References

1. V. Chandola, A. Banerjee and V. Kumar (2009). Anomaly detection: A survey. ACM Computing Surveys 41(3), article 15. [doi:10.1145/1541880.1541882](https://doi.org/10.1145/1541880.1541882)
2. T. Saito and M. Rehmsmeier (2015). The precision-recall plot is more informative than the ROC plot when evaluating binary classifiers on imbalanced datasets. PLOS ONE 10(3): e0118432. [doi:10.1371/journal.pone.0118432](https://doi.org/10.1371/journal.pone.0118432)
3. C. Manca, C. Scano, G. Piras, F. Brau, M. Pintor and B. Biggio (2026). SAGE-5GC: Security-aware guidelines for evaluating anomaly detection in the 5G core network. [arXiv:2602.03596](https://arxiv.org/abs/2602.03596)
4. S. Samarakoon, Y. Siriwardhana, P. Porambage, M. Liyanage, S.-Y. Chang, J. Kim, J. Kim and M. Ylianttila (2022). 5G-NIDD: A comprehensive network intrusion detection dataset generated over 5G wireless network. [arXiv:2212.01298](https://arxiv.org/abs/2212.01298)
5. J. Lam and R. Abbas (2020). Machine learning based anomaly detection for 5G networks. [arXiv:2003.03474](https://arxiv.org/abs/2003.03474)
