## Job Tracking

To track the running jobs, `mcmlog` command can be used. To get the status and runtime of each job, point `mcmlog` to the directory where output log files are contained:
```
mcmlog <dir_with_logs>
```
To manually check for job status using `condor` utilities, one can also execute the following command:
```
condor_q
```
This command will list all jobs of the user in all schedulers in the machine.
