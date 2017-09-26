### Introduction

Aggregation script collects dataset usage records from various streams, such as AAA, EOS, CMSSW and JobMonitoring (CRAB). After that it takes only certain attributes and groups records by dataset name and site name. SQL `count` function is used to count how many times certain dataset in certain site was accessed and how many unique users accessed it.

### Input

Data for CMSSW stream is taken from _/project/awg/cms/cmssw-popularity/avro-snappy_.

Data for AAA stream is taken from _/project/monitoring/archive/xrootd/**enr**/gled_ rather than **raw** (as in spark_utils.py function aaa_tables) because records in **enr** directory contain _src_experiment_site_ and _dst_experiment_site_. _src_experiment_site_ is used as _site_name_ attribute. It is possible to specify custom location for source of AAA stream with _--aaa_hdir_ parameter.

Data for EOS stream is taken from _/project/monitoring/archive/eos/logs/reports/cms_. EOS stream does not have a site name, so it is obtained by joining EOS table with a temporary file_block_site table by file name.

Data for JobMonitoring stream is taken from _/project/awg/cms/jm-data-popularity/avro-snappy_.

### file_block_site table

file_block_site table is created by joining **fdf**, **bdf** and **ddf** tables to get records containing file name, block name and dataset name. After that PhEDEx table is joined on block name. Only site name is used from PhEDEx table. In SQL query site name from PhEDEx is preprocessed to contain only tier, country and lab/university name (e.g. T0_CH_CERN_MSS and T0_CH_CERN_Export is converted to T0_CH_CERN). After this query is done, duplicate rows are eliminated by running separate SQL query with `DISTINCT *`.

### Output records

After aggregation for each stream is finished, all aggregated records are joined together into a single table which is then exported in a CSV format to an output directory. Output directory path is made of path, specified by _--fout_ parameter and subdirectories for year, month and day.
For example: if _--fout_ is _/cms/users/user/_ and date is 2017-02-01 then full output path would be _/cms/users/user/2017/02/01_.

**If output directory already exists, it and all files and directories inside will be deleted before new records are exported there.**

Output record are made of these attributes:

*  Site name - name of location where dataset is located.
*  Dataset name - name of the dataset.
*  Number of accesses - how many times this dataset was accessed from this site (site name).
*  Distinct users - number of distinct users that accessed this dataset from this dataset.
*  Source - stream name from where this record is taken (AAA, CMSSW, EOS, JobMonitoring).
*  Timestamp - date (date only, no time information) as a UNIX timestamp in **milliseconds** in GMT.
*  Site tier - site tier. Same as first part of site name. Does not provide any new information, added only to ease process of filtering/grouping by tier.
*  CPU time - sum of ExeCPU values. If CPU time is not available, -1 is used.
*  primds, procds, tier - dataset name split into separate parts to ease up certain operations with output.

##### Example (spaces added for easier reading):

```
site_name, dataset_name,                                nacc, distinct_users, stream, timestamp,     site_tier, cpu_time, primds,       procds,                tier
T2_US,     /SinglePhoton/Run2016C-15Sep2016-v5/MINIAOD,    9,              1, cmssw,  1485903600000, T2,             123, SinglePhoton, Run2016C-15Sep2016-v5, MINIAOD
```

##### Explanation:

`/SinglePhoton/Run2016C-15Sep2016-v5/MINIAOD` was accessed `9` times by `1` user in `T2_US` site (`T2` tier). Data was taken from `cmssw` stream for 2017-02-01 (`1485903600000`). Sum of CPU time is `123`.

