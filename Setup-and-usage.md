### Cloning from github

Project files are stored in github repository. Files can be cloned by using:

```
git clone https://github.com/vkuznet/CMSSpark.git
```

### Running using bash script

##### Setup

**Aggregation bash script must be modified in order to work correctly.** Configuration instructions can be found [here](https://github.com/vkuznet/CMSSpark/wiki/Aggregation-bash-script#configuration).

Aggregation script `src/bash/run_aggregation.sh` must be set to be executable:

```
chmod +x src/bash/run_aggregation.sh
```

##### Usage

Bash script for data aggregation can be run with or without date parameter. If it's run without date parameter, it will find latest available date.

```
cd src/bash
./run_aggregation.sh
./run_aggregation.sh 20170915
```

In either case, script will check if all streams are ready (don't have tmp suffix) and if output directory does not already exist ([more info](https://github.com/vkuznet/CMSSpark/wiki/Aggregation-bash-script#bash-script-working-algorithm)).

### Running manually

##### Setup

Before script is ran, `PYTHONPATH` and `PATH` environment variables must be updated with `CMSSpark/src/python` and `CMSSpark/bin` directories respectively like this:

```
export PYTHONPATH=$PYTHONPATH:/afs/cern.ch/user/j/jrumsevi/CMSSpark/src/python
export PATH=/afs/cern.ch/user/j/jrumsevi/CMSSpark/bin:$PATH
```

##### Usage

Script works with a single day at a time. Date must be specified after `--date` flag. It must be in YYYYMMDD format. Output directory must be specified after `--fout parameter`. Note that the output will be saved to `<output directory>/YYYY/MM/DD`. Aggregation:

```
run_spark data_aggregation.py --yarn --date 20170915 --fout hdfs:///cms/users/jrumsevi/agg
```

Data upload to MONIT:

```
run_spark cern_monit.py --hdir hdfs:///cms/users/jrumsevi/agg/20170915 --stomp=<path to stomp> --amq <path to credentials json> --aggregation_schema
```

Both scripts have an optional `--verbose` parameter that would enable verbose output.

`--aggregation_schema` is needed in order to use correct scheme so data types (string, int, long) would be correct.
