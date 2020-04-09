# Running FreeSurfer on TACC

### Before you start:
1. Copy data to TACC using scp -r or Globus 
2. Make sure you have a FreeSurfer license file. You can get one from the [FreeSurfer site](https://surfer.nmr.mgh.harvard.edu/fswiki/License).

# Install FreeSurfer

## Option #1: Easy Way

On TACC: <br>
1. Download FreeSurfer directly to TACC

    ```bash
    cd $WORK
    wget -c ftp://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/6.0.0/freesurfer-Linux-centos6_x86_64-stable-pub-v6.0.0.tar.gz
    tar -xvzf ./freesurfer-Linux-centos6_x86_64-stable-pub-v6.0.0.tar.gz
    mv freesurfer 6.0.0
    mkdir freesurfer
    mv 6.0.0 freesurfer/.
    ```

    On local machine: <br>
2. Move FreeSurfer license file to TACC

    ```bash
    scp /path/to/license.txt {username}@stampede2.tacc.utexas.edu:\$WORK/freesurfer/6.0.0/.
    ```

### Resources
[FreeSurfer on HPC](https://docs.hpc.shef.ac.uk/en/latest/iceberg/software/apps/freesurfer.html) <br>

## Option #2: Use neurodocker and docker2singularity to move a container with FreeSurfer to TACC

On local machine:
1. Pull neurodocker: `docker run --rm kaczmarj/neurodocker:0.6.0 ---help`
https://github.com/ReproNim/neurodocker/tree/master/examples
2. Get FreeSurfer license: https://surfer.nmr.mgh.harvard.edu/fswiki/License
3. Generate FreeSurfer dockerfile:

    ```bash
    mkdir ~/freesurfer
    cd ~/freesurfer
    ```
    Copy license.txt to this directory when you get it in your email.

    ```bash
    neurodocker generate docker --base=debian:stretch --pkg-manager=apt \
    --freesurfer version=6.0.0 method=binaries \
    --copy license.txt /opt/freesurfer-6.0.0/ > Dockerfile
    ```

4. Build docker image:

    ```bash
    docker build -t my_freesurfer -f Dockerfile .
    ```
    This takes a while!

5. Convert Docker image to singularity image:

    ```bash
    docker run  -v /var/run/docker.sock:/var/run/docker.sock \
    -v /Volumes/G-DRIVE\ mobile/freesurfer:/output \
    --privileged -t --rm  tacc/docker2singularity \ 
    my_freesurfer
    ```

6. Copy singularity image to tacc: 

    ```bash
    scp -r /Volumes/G-DRIVE\ mobile/freesurfer {username}@stampede2.tacc.utexas.edu:\$WORK/singularity/.
    ```

### Resources
[Neurodocker presentation](http://www.repronim.org/coco2019-training/presentations/containers/exercises/#20) <br>
[Containers on TACC](https://containers-at-tacc.readthedocs.io/en/latest/singularity/00.overview.html) <br>
[Docker2Singularity for TACC](https://github.com/TACC/docker2singularity) <br>

## Option #3: Run FreeSurfer through fMRIprep

Alternatively, if you use fmriprep on TACC, you can use fmriprep to run FreeSurfer with the `--anat-only` flag.

### Resources
[Running fmriprep on clusters](http://www.thememolab.org/resources/2018/02/05/running-bidsapps-on-cluster/) <br>

# Set up FreeSurfer environment

On TACC:
1. Edit your ~.bashrc

    ```bash
    nano ~/.bashrc
    ```

    Add the following lines:

    ```bash
    export FREESURFER_HOME=$WORK/freesurfer/6.0.0
    source $FREESURFER_HOME/SetUpFreeSurfer.sh
    export SUBJECTS_DIR=$WORK/data
    ```
    Do `Ctrl+O` to save
    Do `Ctrl+X, Y` to exit

# Create FreeSurfer jobs to send to queue

1. Create a job submission script to submit FreeSurfer jobs:
    Click [here](https://github.com/UTCogNeuroLab/aging-study/wiki/Guide-to-TACC) for examples.

    Use a launch script to create a job for each subject containing the following code at the end:

    ```bash
    module load tacc-singularity
    recon-all -s sub-{subject} -i $SUBJECTS_DIR/sub-{subject}/anat/sub-{subject}-MPRAGE_T1w.nii.gz -all
    ```

2. Submit each job to the cue using: `sbatch {jobscript}.sh`
3. Monitor jobs: `watch squeue -u {username}`

