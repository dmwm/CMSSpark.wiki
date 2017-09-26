### Bash script working algorithm

Firstly bash script finds newest available AAA, EOS, CMSSW and JM logs and saves dates in YYYYMMDD format. This is achieved by recursively listing all directories in hadoop file system. Script then checks if dates for all sources are equal. If yes, then it is checked if output for such date exists. If it does exist, script quits, because it was already run for this day. If it does not exist, script runs with given date. Note that if outputs are available for 2017-09-15, 2017-09-15, 2017-09-15 and 2017-09-14, script will not run at all rather than running for 2017-09-14!

### Configuration

All constants that must be set are in `run_aggregation.sh` lines 41-48.

Directories of input of all four (AAA, CMSSW, EOS and JobMonitoring) streams. Script uses these directories to find latest available date and check if all streams are ready. Change only if default values are not suitable/relative for aggregation.
```
aaa_dir="/project/monitoring/archive/xrootd/enr/gled"
cmssw_dir="/project/awg/cms/cmssw-popularity/avro-snappy"
eos_dir="/project/monitoring/archive/eos/logs/reports/cms"
jm_dir="/project/awg/cms/jm-data-popularity/avro-snappy"
```

***

Output directory. Additional year, month and day subdirectories will be added ([more info](https://github.com/vkuznet/CMSSpark/wiki/Data-collection-and-aggregation-script#output-records)).
```
output_dir="hdfs:///cms/users/jrumsevi/agg"
```

***

Path for `stomp`. It is needed for file upload to MONIT.
```
stomp_path="/afs/cern.ch/user/j/jrumsevi/CMSSpark/static/stomp.py-4.1.15-py2.7.egg"
```

***

Credentials for uploading data to MONIT.
```
credentials_json_path="/afs/cern.ch/user/j/jrumsevi/amq_broker.json"
```

***

Keytab file ([more info and generation](https://github.com/vkuznet/CMSSpark/wiki/Cron-job-and-keytab#keytab-file)) is used for renewing session while running as cron job. If script will not be used as cron job, value can be set to any direction. Or commented-out together with lines 51-52 (`principal=...` and `kinit ...`).
```
keytab_dir="/afs/cern.ch/user/j/jrumsevi/agg.keytab"
```
