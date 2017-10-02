### Cloning from github

Project files are stored in github repository. Files can be cloned by using:

```
git clone https://github.com/vkuznet/CMSSpark.git
```

### Running using bash script

```
# located CMSSpark on your system
wdir=$/path/CMSSpark
export PATH=$wdir/bin:$PATH
export PYTHONPATH=$wdir/src/python:$PYTHONPATH
CMSSPARK_CONF=$widr/etc/conf.json
# run run_aggregation script with certain date
run_aggregation $CMSSPARK_CONF 20170928 2>&1 1>& 20170928.log &
```

### Bash script working algorithm

Firstly bash script finds newest available AAA, EOS, CMSSW and JM logs and
saves dates in YYYYMMDD format. This is achieved by recursively listing all
directories in hadoop file system. Script then checks if dates for all sources
are equal. If yes, then it is checked if output for such date exists. If it
does exist, script quits, because it was already run for this day. If it does
not exist, script runs with given date. Note that if outputs are available for
2017-09-15, 2017-09-15, 2017-09-15 and 2017-09-14, script will not run at all
rather than running for 2017-09-14!

### Configuration

Configuration should be provided by external JSON file. An example of
configuration can be found in [etc/conf.json](https://github.com/vkuznet/etc/conf.json).
The configuration files should provides the following attributes:
- location of aaa,cmssw,eos,jm directories to read data from defined as
  aaa_dir, cmssw_dir, eos_dir and jm_dir, respectively
- output directory to store aggregation results on HDFS
- sompt path to locate stomp.py module
- credentions should point to a json file which contains credentials
  information
- keytab provides location of kerberos keytab file to be used

Here is an example of configuration file:

```
{
    "output_dir" : "hdfs:///cms/users/vk/agg",
    "stomp_path" : "/data/users/vk/CMSSpark/static/stomp.py-4.1.15-py2.7.egg",
    "credentials" : "/data/users/vk/CMSSpark/acronjob/amq_broker.json",
    "keytab" : "/data/users/vk/CMSSpark/acronjob/agg.keytab",
    "aaa_dir" : "/project/monitoring/archive/xrootd/enr/gled",
    "cmssw_dir" : "/project/awg/cms/cmssw-popularity/avro-snappy",
    "eos_dir" : "/project/monitoring/archive/eos/logs/reports/cms",
    "jm_dir" : "/project/awg/cms/jm-data-popularity/avro-snappy"
}
```

### Running individual steps
`run_aggregation` script constits of two steps:
- the aggregation part which collects information from various HDFS streams
- MONIT submission part which submits aggregation information from previous
  step into CERN MONIT system
If necessary, those steps can be run separately.

##### Aggregation part

Script works with a single day at a time. Date must be specified after `--date` flag. It must be in YYYYMMDD format. Output directory must be specified after `--fout parameter`. Note that the output will be saved to `<output directory>/YYYY/MM/DD`. Aggregation:

```
run_spark data_aggregation.py --yarn --date 20170915 --fout hdfs:///cms/users/vk/agg
```

#### Data upload to MONIT

```
run_spark cern_monit.py --hdir hdfs:///cms/users/vk/agg/20170915 --stomp=<path to stomp> --amq <path to credentials json> --aggregation_schema
```

Both scripts have an optional `--verbose` parameter that would enable verbose output.

`--aggregation_schema` is needed in order to use correct scheme so data types (string, int, long) would be correct.
