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
        ##################################
        #                                #
        #  Carbon footprint on <server>  #
        #       - user: <username> -     #
        #   (2025-12-18 / 2026-12-18)    #
        #                                #
        ##################################


              --------------
             |   5 kgCO2e   |
              --------------

    ...This is equivalent to:
         - 5.1 tree-months
         - driving 26 km
         - 0.09 flights between Paris and London

    ...15.5% of the jobs failed, these represent a waste of 2 kgCO2e (2.5 tree-months).
    ...On average, the jobs request at least 21.0 times the memory needed. By only requesting the memory needed, 1 kgCO2e (1.4 tree-month) could have been saved.

    Energy used: 23.28 kWh
         - CPUs: 5.94 kWh (25.50%)
         - GPUs: 7.83 kWh (33.65%)
         - Memory: 6.30 kWh (27.06%)
         - Data centre overheads: 3.21 kWh (13.79%)
    Carbon intensity used for the calculations: 199 gCO2e/kWh

    Summary of usage:
    - First/last job recorded on that period: 2026-02-11/2026-12-16
    - Number of jobs: 600 (507 completed)
    - Core hours used/charged: 4,149.4 (CPU), 19.6 (GPU), 4,169.0 (total).
    - Total usage time (i.e. when cores were performing computations):
        - CPU: 37 days 04:24:24.259000 (892 hours)
        - GPU: 0 days 19:35:01 (20 hours)
    - Total wallclock time: 10 days 11:45:02
    - Total memory requested: 46,504 GB

    Limitations to keep in mind:
         - The workload manager doesn't alway log the exact CPU usage time, and when this information is missing, we assume that all cores are used at 100%.
         - For now, we assume that for GPU jobs, the GPUs are used at 100% (as the information needed for more accurate measurement is not available)
         (this may lead to slightly overestimated carbon footprints, although the order of magnitude is likely to be correct)
         - Conversely, the wasted energy due to memory overallocation may be largely underestimated, as the information needed is not always logged.

    Any bugs, questions, suggestions? Post on GitHub (GreenAlgorithms/GreenAlgorithms4HPC) or email LL582@medschl.cam.ac.uk
    --------------------------------------------------------------------------------
    Calculated using the Green Algorithms framework: www.green-algorithms.org
    Please cite https://onlinelibrary.wiley.com/doi/10.1002/advs.202100707
```

Here are the answers for this example output:

1. 5 kgCO2e
2. 2 kgCO2e
3. 199 gCO2e/kWh

::::
:::::

TODO: The next part will walkthrough running an example job and measuring its carbon footprint. We will discuss the SLURM options which relate to the number of CPUs, GPUs, and memory. Then, we wil run the job and run the calculator on that job only to identify room for improvement. The next challenge will get learners to make the job use resources more efficiently. Ideally the job would use some level of multiprocessing or distribution over compute nodes.

NOTE: It could be considered a waste of energy doing the above exercise. Instead some practical guidance on deciding the amount of resources to use could be good, along with a discussion exercise on identifying parts of SLURM config which could be used to reduce environmental impact.

::::::::::::::::::::::::::::::::::::: keypoints 

- TODO

::::::::::::::::::::::::::::::::::::::::::::::::
