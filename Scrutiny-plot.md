## Strategy
In order to produce scrutiny plot we perform several steps to aggregate the data:
- collect phedex snapshot for desired period of time, e.g. 1 year
  - aggregate all phedex dataframes into single one which provides number of days each dataset present on a specific site
- collect dataset, campaign, release, era aggregated dataframes for desired period of time

### collection of phedex DataFrames
`run_phedex.sh` script
```
#!/bin/bash
hdir=hdfs:///cms/users/vk
dates=`python src/python/CMSSpark/dates.py --range --format="%Y%m%d" --ndays=346`
for d in $dates; do
    cmd="PYTHONPATH=$PWD/src/python bin/run_spark phedex.py --yarn --fout=$hdir --date=$d"
    echo $cmd
    PYTHONPATH=$PWD/src/python bin/run_spark phedex.py --yarn --fout=$hdir --date=$d
done
```
runs over PhEDEx snapshots on HDFS and collects the following dataframes:
```
date, site, dataset, size, replica_date, groupid
```

We run this script as following:
```
./run_phedex.sh 2>&1 1>& phedex.log < /dev/null &
```

Finally, we use either python or Go code to merge all phedex dataframes into single one
```
go run src/Go/mergePhedex.go -idir=$PWD/phedex -fout phedex.csv -dates 20170101-20171212 2>&1 1>& phedex.log
```