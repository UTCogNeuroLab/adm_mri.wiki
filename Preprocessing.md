# Overview

Using data collected on a Siemens Skyra 3T, we convert DICOMS to NIFTI, organize data into BIDS format, use MRIQC for quality analysis, and run fMRIprep for minimal preprocessing.

## Getting started
* Make sure you have [Docker](https://docs.docker.com/engine/installation/) installed, and the other requirements
* After running each step, be sure to update the subject's status in the **AgingDataProgress.xlsx** sheet on the Aging_DecMem Google Drive.

<br/>

## BIDS conversion 

**Convert images to BIDS format with Heudiconv**

* Make sure subject's raw DICOM files are in ~/Scan_Data/RAW/Adm_{subject ID}
* Open a bash shell in Terminal and type the following command:

```bash
sh /Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS/derivatives/code/bids_main.sh
```
* When prompted, enter the subject ID.

This script will:
* Use [heudiconv](https://github.com/nipy/heudiconv) to convert DICOMs to nifti format, and rename files according to the [BIDS specification](https://bids.neuroimaging.io/)
* Use [pydeface](https://github.com/poldracklab/pydeface) to remove facial structure from anatomical images.
* Account for scans with multiple fieldmaps, and update fieldmap json files to include corresponding functional images
* Zip raw scan directories after BIDS conversion to conserve space

<br/>

**Convert Behavioral Data**

* Open a bash shell in Terminal and type the following command:

```bash
sh /Volumes/schnyer/Aging_DecMem/Scan_Data/Behavioral/BIDS_conversion.sh
```
* When prompted, enter the subject ID.

<br/>

**Check for errors using BIDS Validator**

Upload the BIDS directory to the [BIDS Validator website](http://bids-standard.github.io/bids-validator/) and check to make sure there are no errors.

<br/>

## MRIQC
MRIQC is a tool used to predict the quality of scans through quality metrics and visual reports. You can read more about MRIQC[here](https://mriqc.readthedocs.io/en/stable/docker.html).

To run MRIQC:

**Participant level command**\
We use a FD threshold of 0.25 mm for rsfMRI and 0.50 mm for task fMRI

```bash
docker run -it --rm -v \
/Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS/:/data:ro\
 -v /Volumes/schnyer/Aging_DecMem/Scan_Data/MRIQC/:/out \
poldracklab/mriqc:0.9.10 /data /out participant \
--fd_thres 0.25 --no-sub -vvv \
--participant_label 3XXXX 
```

<br/>

**Group level command**

```bash
docker run -it --rm -v \
/Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS/:/data:ro \
/Volumes/schnyer/Aging_DecMem/Scan_Data/MRIQC/:/out \
poldracklab/mriqc:0.9.10 \
/data /out group -m {T1w,bold} 
```

Review group mriqc report and copy values to the MRIQC sheet on ~/Scan_Data/AgingDataProgress.xlsx

<br/>

## fMRIPrep
fMRIPrep is a functional magnetic resonance imaging (fMRI) data preprocessing pipeline that is designed to provide an easily accessible, state-of-the-art interface that is robust to variations in scan acquisition protocols and that requires minimal user input, while providing easily interpretable and comprehensive error and output reporting. It performs basic processing steps (coregistration, normalization, unwarping, noise component extraction, segmentation, skullstripping etc.) providing outputs that can be easily submitted to a variety of group level analyses, including task-based or resting-state fMRI, graph theory measures, surface or volume-based statistics, etc.

To install fMRIPrep, follow the [Installation instructions](https://fmriprep.readthedocs.io/en/stable/installation.html).

```bash
pip3 install --user --upgrade fmriprep-docker

nano ~/.bash_profile

#add these lines to ~/.bash_profile
export PATH=$PATH:/Users/memlab/Library/Python/3.7/bin
alias fmriprep-docker='/Users/memlab/Library/Python/3.7/bin/fmriprep-docker'

#control+o
#control+x
```

**Preparation**
1. Make sure Docker is running.
2. Make sure you're connected to [psyimage](http://github.com/UTCogNeuroLab/AgingStudy/wiki/Accessing-PsyImage) and are in the **schnyer** directory.
3. You will need to specify the path to a freesufer license file. If you do not already have a freesurfer license, you can obtain one [here](https://surfer.nmr.mgh.harvard.edu/fswiki/License).
4. The fmriprep-docker path should be added to ~/.bash_profile if it isn't already. You can check this with `more ~/.bash_profile`. It should contain the following lines:

```bash
export PATH=$PATH:/Users/memlab/Library/Python/3.7/bin
alias fmriprep-docker='/Users/memlab/Library/Python/3.7/bin/fmriprep-docker'
```

**Running fMRIPrep**

Open Terminal and copy these commands:
```bash
export FS_LICENSE=/Users/memlab/license.txt

fmriprep-docker /Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS \
/Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS/derivatives \
participant --notrack --ignore slicetiming -v --skip_bids_validation --mem_mb 8000 --output-spaces fsaverage5 \
--participant_label 3XXXX

```

<br/>

**Running fMRIPrep with Freesurfer only**

```bash
export FS_LICENSE=/Users/memlab/license.txt

fmriprep-docker /Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS \
/Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS/derivatives \
participant -w /Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS/derivatives \
--notrack --ignore slicetiming -v --skip_bids_validation --mem_mb 8000 --anat-only --output-spaces fsaverage5 --anat-only \
--participant_label 3XXXX

```
**Important Note About fMRIPrep 1.5.0** <br>

Because we are using fMRIPrep version 1.5.0, you will see the following error message: <br>

WARNING: Version 1.5.0 of fMRIPrep (current) has been FLAGGED
(reason: Nipype unstable). <br>
That means some severe flaw was found in it and we strongly
discourage its usage. <br>

There will be a delay, but fMRIPrep should eventually continue to run. If it errors out, please contact the lab manager.

**How To Re-Run Freesurfer on Subjects with Errors**

1. Delete **only** that subject's folder from within the /Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS/derivatives/freesurfer directory.
2. Delete **only** that subject's folder and html report from within the /Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS/derivatives/fmriprep_wf directory.
3. Delete **only** that subject's folder and html report from within the /Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS/derivatives/fmriprep directory.
4. Enter the same fmriprep command as above and update status on the **AgingDataProgress.xlsx** sheet on the Aging_DecMem Google Drive.
5. If error persists, contact the lab manager.

[Documentation available here](https://fmriprep.readthedocs.io/en/stable/)

