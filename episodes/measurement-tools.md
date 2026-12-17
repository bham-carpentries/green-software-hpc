---
title: 'Measurement Tools'
teaching: 10
exercises: 2
---

:::::::::::::::::::::::::::::::::::::: questions

- How do you write a lesson using R Markdown and `{sandpaper}`?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain how to use markdown with the new lesson template
- Demonstrate how to include pieces of code, figures, and nested challenge blocks

::::::::::::::::::::::::::::::::::::::::::::::::

## Introduction

Calculating your HPC emissions manually can take time and require accurate estimates of energy consumption. HPC providers might implement tools to help you calculate your emissions. Examples of such tools include the [Green Algorithms 4 HPC](http://www.green-algorithms.org/GA4HPC/) or [Code Carbon](https://codecarbon.io).

## Green Algorithms 4 HPC

::::: instructor

This section assumes learners have access to a HPC with [Green Algorithms 4 HPC](http://www.green-algorithms.org/GA4HPC/) installed and configured.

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

Run the `myCarbonFootprint.sh` script to calculate your carbon footprint in the last year.

:::::

```bash
nano green-hpc-example.sh
```

In the text editor, paste the following job script:

```bash
# TODO: example job script with some resource over-allocation
```

Submit the job:

```bash
sbatch green-hpc-example.sh
```

Once the job is complete, load the Slurm helpers module:

```bash
module load slurm-helpers
```

Then, run Green Algorithms 4 HPC. We will specify the job ID of our previous example job to get its statistics in isolation.

```bash
myCarbonFootprint.sh --filterJobIDs [EXAMPLE_JOB_ID]
```

You should get the following output:

```text
TODO: add output
```

::::::::::::::::::::::::::::::::::::: keypoints 

- Use `.md` files for episodes when you want static content
- Use `.Rmd` files for episodes when you need to generate output
- Run `sandpaper::check_lesson()` to identify any issues with your lesson
- Run `sandpaper::build_lesson()` to preview your lesson locally

::::::::::::::::::::::::::::::::::::::::::::::::
