<a className="gh-badge" href="https://datahub.io/core/cirp-survey-of-freshmen"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

In 2014, 86% of first-year students at US four-year colleges and universities said getting a better job was a very important reason to go to college; fewer than half said becoming more cultured. The data is UCLA's 2014 CIRP Freshman Survey of about 150,000 first-time, full-time students, broken down by type of college, with the list of colleges taking part.

## Data

Data comes from The Cooperative Institutional Research Program (CIRP) administered
by the Higher Education Research Institute at UCLA https://www.heri.ucla.edu/monographs/TheAmericanFreshman2014.pdf

It consists of several types of information:

1. Information obtained from the survey of freshmen about their opinions, politics,race, wealth, social status etc in file `freshmen-survey.csv`
2. Information about institutions participating in the 2014 CIRP Freshman Survey in file `institutions.csv`
3. Estimated standard errors of percentages for comparison groups of various sizes in file `standard-errors.csv`

## Preparation

The script works with python 3. To install required modules run

```
pip install -r scripts/requirements.txt
```

Also make note that java must also be installed on the system. To get the final data, use script process.py to extract resources from the file
TheAmericanFreshman2014.pdf. The script splits the document into pages and parses tables which are then merged into three resources.

```
to get freshmen-survey.csv, institutions.csv, standard-errors.csv
scripts/process.py
```

## License

The report is © 2014 the Regents of the University of California. This dataset holds only the figures from its tables, which are facts; the Public Domain Dedication and License (PDDL) covers our packaging of them, not the report. Please cite the report when you use the numbers.
