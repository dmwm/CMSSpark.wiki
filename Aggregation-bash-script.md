### How to run
In order to run aggregation script user needs setup
account on analytix cluster, obtain CMSSpark code and perform the following
command:

```
git clone git@github.com:vkuznet/CMSSpark.git
cd CMSSpark
PYTHONPATH=$PWD/src/python src/bash/run_aggregation.sh etc/conf.json 20170928 2>&1 1>& 20170928.log &
```

In fact, you may relocation run_aggregation.sh script elsewhere and used it
from there by specifying appropriate (python) paths. The user needs to provide
a date (in this example is 20170928) which will be used by script to collect
the data.

### Bash script working algorithm

Firstly bash script finds newest available AAA, EOS, CMSSW and JM logs and saves dates in YYYYMMDD format. This is achieved by recursively listing all directories in hadoop file system. Script then checks if dates for all sources are equal. If yes, then it is checked if output for such date exists. If it does exist, script quits, because it was already run for this day. If it does not exist, script runs with given date. Note that if outputs are available for 2017-09-15, 2017-09-15, 2017-09-15 and 2017-09-14, script will not run at all rather than running for 2017-09-14!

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
