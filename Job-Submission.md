## Job Submission

Using `mcmtest` package, test jobs for requests can be executed in LXPlus nodes. To do this, first place list of prepIDs in a specific directory for the request under `requests` folder. For each year, place list of prepIDs in a .txt file named `requestlist{year}.txt`. 

Once this list of prepIDs of the requests to be submitted are ready, `mcmsubmit` command can be used to submit jobs via HTCondor. To do this, one needs to execute `mcmsubmit` with the **specified request name** under `requests` directory. 

To specify jobs for which years will be submitted, `mcmsubmit` accepts two possible options. If jobs are going to be submitted for requests for all years, run `mcmsubmit` with `--allyears` option. Otherwise, one can specify the years using `--year` option. One of these two options **must** be specified, otherwise `mcmsubmit` will throw an error. 

As an example, if the name of the request is `HToTTbar`, following command will submit jobs for all years:
```
mcmsubmit HToTTbar --allyears
```
For the same request, if we only want to submit jobs for 2017 and 2018 requests, we can instead execute:
```
mcmsubmit HToTTbar --year 2017 2018
```

### The Desired Operating System on Worker Nodes
On LXPlus, jobs will be sent to nodes with CentOS 7 by default. However, `mcmsubmit` also supports job submission to nodes that have Scientific Linux 6. If the desired OS is Scientific Linux 6, instead of CentOS 7, use `--nodeos` option as follows:
```
mcmsubmit HToTTbar --year 2017 2018 --nodeos slc6
```
**NOTE:** If during the local test, code will be compiled according to slc6 architecture, we recommend setting the node OS option to slc6. 

### Dry Run Option
`mcmsubmit` also supports dry run option, for which all code will be executed until the job submission, and no actual job submissions will be made. This option can be used for test/debugging purposes. To run `mcmsubmit` with dry run option, invoke the `--dry` flag:
```
mcmsubmit HToTTbar --year 2017 2018 --nodeos slc6 --dry
```


