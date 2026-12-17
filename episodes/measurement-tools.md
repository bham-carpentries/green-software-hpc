---
title: 'Measurement Tools'
teaching: 40
exercises: 20
---

:::::::::::::::::::::::::::::::::::::: questions

- TODO

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- TODO

::::::::::::::::::::::::::::::::::::::::::::::::

## Introduction

Calculating your HPC emissions manually can take time and require accurate estimates of energy consumption. HPC providers might implement tools to help you calculate your emissions. Examples of such tools include the [Green Algorithms 4 HPC](http://www.green-algorithms.org/GA4HPC/) or [Code Carbon](https://codecarbon.io).

## Green Algorithms 4 HPC

::::: instructor

This section assumes learners have access to a HPC with [Green Algorithms 4 HPC](http://www.green-algorithms.org/GA4HPC/) installed and configured. Learners without access could be given the option to team up with those with access or to not participate.

:::::

The [Green Algorithms 4 HPC](http://www.green-algorithms.org/GA4HPC/) tool allows a user to calculate the total emissions from their HPC use and provides some further statistics on the efficiency of their jobs.

Login to your HPC and launch a Bash shell. Load the necessary software modules required by your HPC to run Green Algorithms 4 HPC. Then, run the following script with the help option:

```bash
myCarbonFootprint.sh -h
```

This should output the following help text:

```output
usage: myCarbonFootprint.sh      [-h] [-S STARTDAY] [-E ENDDAY] [--filterCWD]
                                 [--filterJobIDs FILTERJOBIDS]
                                 [--filterAccount FILTERACCOUNT] [--reportBug]
                                 [--reportBugHere]
                                 [--useCustomLogs USECUSTOMLOGS]

Calculate your carbon footprint on CSD3.

optional arguments:
  -h, --help            show this help message and exit
  -S STARTDAY, --startDay STARTDAY
                        The first day to take into account, as YYYY-MM-DD
                        (default: 2022-01-01)
  -E ENDDAY, --endDay ENDDAY
                        The last day to take into account, as YYYY-MM-DD
                        (default: today)
  --filterCWD           Only report on jobs launched from the current
                        location.
  --filterJobIDs FILTERJOBIDS
                        Comma seperated list of Job IDs you want to filter on.
  --filterAccount FILTERACCOUNT
                        Only consider jobs charged under this account
  --customSuccessStates CUSTOMSUCCESSSTATES
                        Comma-separated list of job states. By default, only
                        jobs that exit with status CD or COMPLETED are
                        considered succesful (PENDING, RUNNING and REQUEUD are
                        ignored). Jobs with states listed here will be
                        considered successful as well (best to list both
                        2-letter and full-length codes. Full list of job
                        states:
                        https://slurm.schedmd.com/squeue.html#SECTION_JOB-
                        STATE-CODES
  --reportBug           In case of a bug, this flag logs jobs informations so
                        that we can fix it. Note that this will write out some
                        basic information about your jobs, such as runtime,
                        number of cores and memory usage.
  --reportBugHere       Similar to --reportBug, but exports the output to your
                        home folder
  --useCustomLogs USECUSTOMLOGS
                        This bypasses the workload manager, and enables you to
                        input a custom log file of your jobs. This is mostly
                        meant for debugging, but can be useful in some
                        situations. An example of the expected file can be
                        found at `example_files/example_sacctOutput_raw.tsv`.
```

::::: challenge

### Run Green Algorithms 4 HPC

Run the `myCarbonFootprint.sh` script to calculate your carbon footprint over the last 12 months and answer the following questions:

1. What is the total CO2e for jobs in that time period?
2. What is the total CO2e wasted on failed jobs?
3. What is the carbon intensity of your computation in that time period?

If you have not run any jobs during that time period, use an earlier start time. If you have not run any jobs on the HPC at all, find someone who has and ask them to run the script (or ask another learner).

:::: solution

The output of the tool might be different for everyone. Here is some example output:

```output
# TODO: add example output
```

Here are the answers for this example output:

1. TODO
2. TODO
3. TODO

::::
:::::

TODO: The next part will walkthrough running an example job and measuring its carbon footprint. We will discuss the SLURM options which relate to the number of CPUs, GPUs, and memory. Then, we wil run the job and run the calculator on that job only to identify room for improvement. The next challenge will get learners to make the job use resources more efficiently. Ideally the job would use some level of multiprocessing or distribution over compute nodes.

::::::::::::::::::::::::::::::::::::: keypoints 

- TODO

::::::::::::::::::::::::::::::::::::::::::::::::
