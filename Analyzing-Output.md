## Analyzing Output

The output log files of jobs can be processed with `mcmanalyze` command. Executing this command, one can parse the relevant log files for each request, and extract some key values for the request, and dump the parameters to a CSV file with prepIDs. The following parameters will be parsed in the log files:
- Cross-section
- Filter and match efficiencies
- Time/event
- Size/event

The values will be dumped to a CSV file, called `mcmvalues.csv`, located in the output directory of the request, under a sub-directory called `csv`. 

To use the command, just execute it with the name of the request as follows:
```
mcmanalyze <request_name>
```
Note that the request name **must** match the name of directory under `requests` directory.
