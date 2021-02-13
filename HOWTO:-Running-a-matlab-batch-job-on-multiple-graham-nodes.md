## Matlab batch over graham

This how will describe how to easily run a matlab script parallelized over as many graham nodes as possible. This will use a list to iterate over, and the `joblistSubmit` script. 

You will need:
 * The matlab function you want to run, which should take some argument (e.g. subject id, image file, etc..) as one of it's inputs. 
 * A text file of the inputs you want to run through (e.g. list of subject ids, one per line). 
 
Note: You need to add `module load matlab` to your profile, or use the `-E env_script` option of `joblistSubmit` to source a script that contains that line.

### Step 0: 

Suppose your matlab file is `doSomething.m`:
```
function doSomething( subj_id )
  ...
end
```

You have created a list of subjects (from text editor), `subj_list.txt`:
```
sub-001
sub-002
sub-004
```

### Step 1: Create the list of jobs

Your jobs will be running `matlab -batch "cd myfolder; doSomething('subjid')"`, so you need to produce a text file, `myjoblist.txt` that has this on each line, iterating through all the subject ids. 

One way to do this is to run:
```
for i in `cat subj_list.txt`; do echo matlab -batch "\"cd myfolder; doSomething('${i}')\""; done    >  myjoblist.txt
```
Note: The double quotes around the -batch argument are required, which is why the `\"` characters are needed when the echo command is used. 

### Step 2: Use joblistSubmit to run your job

This command will create a SLURM script to run your job, and do a dry run (but not actually submit the job):
```
joblistSubmit myjoblist.txt -t
```

The job will be created under a `jobs/` folder in your current directory. To actually submit the job, you can run the above command without the `-t` flag, or simply run `sbatch <jobfile>.job`. 

Note 1: You can use the `-j` option to specify different resource requirements
Note 2: The job uses SLURM arrays, so when you submit, you will see only one entry when it is queued, but many more once it starts running