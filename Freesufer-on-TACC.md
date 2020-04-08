## Start here!
1. Copy data to TACC using scp -r or Globus 
2. Install Docker: https://www.docker.com/

## On local machine:
1. Pull neurodocker: `docker run --rm kaczmarj/neurodocker:0.6.0 ---help`
https://github.com/ReproNim/neurodocker/tree/master/examples
2. Get freesurfer license: https://surfer.nmr.mgh.harvard.edu/fswiki/License
3. Generate freesurfer dockerfile:

```
mkdir ~/freesufer
cd ~/freesurfer
```
Copy license.txt to this directory when you get it in your email.

```
neurodocker generate docker --base=debian:stretch --pkg-manager=apt \
  --freesurfer version=6.0.0 method=binaries --copy license.txt /opt/freesurfer-6.0.0/ > Dockerfile
```

4. Build docker image:
```
docker build -t my_freesurfer -f Dockerfile .
```
This takes a while!

5. Convert Docker image to singularity image:

```
docker run  -v /var/run/docker.sock:/var/run/docker.sock  -v /Volumes/G-DRIVE\ mobile/freesurfer:/output  --privileged -t --rm  tacc/docker2singularity \ my_freesurfer
```

6. Copy singularity image to tacc: 

scp -r /Volumes/G-DRIVE\ mobile/freesurfer mcm5324@stampede2.tacc.utexas.edu:/work/06089/mcm5324/stampede2/singularity/.
You will need your tacc login credentials and phone authentication.

## On TACC:
1. Set environment variables in bash profile on TACC:

`nano ~/.bashrc` <br>
Ctrl+O, Ctrl+X

2. Create a job submission script to submit Freesurfer jobs:
Examples here: https://github.com/UTCogNeuroLab/aging-study/wiki/Guide-to-TACC
Use a launch script to create one for each subject.

Should commands like this at the end: 

```bash
module load tacc-singularity
export FREESURFER_HOME=/work/06089/mcm5324/stampede2/singularity/freesurfer
export SUBJECTS_DIR=/work/06089/mcm5324/stampede2/BIDS2
export FREESURFER_LICENSE=/work/06089/mcm5324/stampede2/singularity/freesufer/license.txt
singularity run $FREESURFER_HOME/my_freesurfer-2020-04-08-6863dc1066f7.img recon-all -subjid sub-30004-1 -all
```

Alternatively, if you use fmriprep on TACC, you can use fmriprep to run Freesufer by using the following command in your job submission script:

```bash
singularity run --cleanenv $WORK/singularity/fmriprep-latest.simg     /work/06089/mcm5324/stampede2/BIDS2 /scratch/06089/mcm5324/     participant     --nthreads 8 --mem_mb 32000     --ignore slicetiming     --anat-only     --fs-license-file /work/04171/dpisner/stampede2/freesurfer/license.txt     -w /scratch/06089/mcm5324/ --participant_label 30008 --skip_bids_validation
```

3. `sbatch {jobscript}.sh`
4. Monitor job: `watch squeue -u {username}`

## Resources
[Neurodocker presentation](http://www.repronim.org/coco2019-training/presentations/containers/exercises/#20) <br>
[Containers on TACC](https://containers-at-tacc.readthedocs.io/en/latest/singularity/00.overview.html) <br>
[Docker2Singularity for TACC](https://github.com/TACC/docker2singularity) <br>
[Running fmriprep on clusters](http://www.thememolab.org/resources/2018/02/05/running-bidsapps-on-cluster/) <br>
[Removing Docker containers](https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes) <br>
[Freesurfer on HPC](https://docs.hpc.shef.ac.uk/en/latest/iceberg/software/apps/freesurfer.html) <br>