## Log in
`ssh username@stampede2.tacc.utexas.edu` <br>

You will need your phone!

## Transfer files

From local to TACC: <br>
`scp /path/to/local/file username@stampede2.tacc.utexas.edu:/path/to/tacc/destination`

From TACC to local: <br>
`scp username@stampede2.tacc.utexas.edu:/path/to/tacc/file /path/to/local/destination`

You can also use Globus for transferring files to and from TACC.

## Submit jobs
[Example launch script](https://github.com/UTCogNeuroLab/aging-study/blob/master/mri/tacc_files/fmriprep_launch.sh) <br>
This will write multiple job submission files

[Example job script](https://github.com/UTCogNeuroLab/aging-study/blob/master/mri/tacc_files/fmr_40779) <br>
This is an example of the submission file.

To submit a job to the queue from a login node, use the command: <br>
`sbatch job_script_name`

## Check jobs
Check the status of your jobs using the command: <br>
`squeue -u username`

## Cancel jobs
Cancel jobs using the command:
`scancel job_number`

You can find the job number when you use the `squeue` command.