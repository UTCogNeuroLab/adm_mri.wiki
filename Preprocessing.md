# Overview

Using data collected on a Siemens Skyra 3T, we convert DICOMS to NIFTI, organize data into BIDS format, use MRIQC for quality analysis, and run fMRIprep for minimal preprocessing.

The following commands are given as an example for subject number 30000.

Make sure subject's raw DICOM files are in ~/Scan_Data/RAW/Adm_{subject ID}



## Download data from Osirix

1. Download BIC scans as zip files from [Osirix](https://osirix.irc.utexas.edu:3333)
2. Open using [Osirix Lite](https://www.osirix-viewer.com/osirix/osirix-md/download-osirix-lite/)
3. Click **Export** and select the following options:
* Hierarchical
* Decompress all DICOM files
* Patient's name
* Accession Number
* Series Name
4. Save exported data to `/Volumes/schnyer/Aging_DecMem/Scan_Data/RAW/`. The subject directory should be called `Adm_{subject ID}` - make sure that this directory name is in the correct format.

## BIDS conversion with Heudiconv
**CURRENTLY TESTING**

1. Run Heudiconv

Open a bash shell in Terminal and type the following command, **replacing 30000 with the subject ID:**

```bash
docker run --rm -it -v \
/Volumes/schnyer/Aging_DecMem/Scan_Data:/base nipy/heudiconv:latest \
-d /base/RAW/Adm_{subject}/*/*/*.dcm \
-o /base/BIDS \
-f /base/BIDS/derivatives/code/heuristic.py \
-c dcm2niix --overwrite -b \
-s 30000
```

2. Convert fieldmaps

In Terminal, type: `python3 fix_fmaps.sh`
You will be prompted for the participant's ID.

3. Check for errors using BIDS Validator
Upload the BIDS directory to the [BIDS Validator website](http://bids-standard.github.io/bids-validator/) and check to make sure there are no errors.

## mriqc
Requires [Docker](https://docs.docker.com/engine/installation/).\
Documentation available [here](https://mriqc.readthedocs.io/en/stable/docker.html).

To run mriqc:

*Participant level command*\
Currently using a fd threshold of 0.25 mm for rsfMRI and 0.50 mm for task fMRI

```bash
docker run -it --rm -v \
/Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS/:/data:ro\
 -v /Volumes/schnyer/Aging_DecMem/Scan_Data/MRIQC/:/out \
poldracklab/mriqc:0.9.10 /data /out participant \
--fd_thres 0.25 --no-sub -vvv \
--participant_label 30000 
```
*Group level command*

```bash
docker run -it --rm -v \
/Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS/:/data:ro \
/Volumes/schnyer/Aging_DecMem/Scan_Data/MRIQC/:/out \
poldracklab/mriqc:0.9.10 \
/data /out group -m {T1w,bold} 
```

#### Update excel sheet with information about scan quality
Review group mriqc report and copy values to ~/Scan_Data/AgingDataProgress.xlsx

## fmriprep
Requires [Docker](https://docs.docker.com/engine/installation/).\
You will need to specify the path to a freesufer license file. 
If you do not already have a freesurfer license, you can obtain one [here](https://surfer.nmr.mgh.harvard.edu/fswiki/License).

[Installation instructions](https://fmriprep.readthedocs.io/en/stable/installation.html)

To install fmriprep:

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
2. Make sure you're connected to [psyimage](http://github.com/UTCogNeuroLab/AgingStudy/wiki/Accessing-PsyImage)
3. The fmriprep-docker path should be added to ~/.bash_profile if it isn't already. You can check this with `more ~/.bash_profile`. It should contain the following lines:

```bash
export PATH=$PATH:/Users/memlab/Library/Python/3.7/bin
alias fmriprep-docker='/Users/memlab/Library/Python/3.7/bin/fmriprep-docker'
```

**Running fmriprep**

Open Terminal and copy these commands:
```
export FS_LICENSE=/Users/memlab/license.txt

fmriprep-docker /Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS \
/Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS/derivatives \
participant --notrack --ignore slicetiming -v --skip_bids_validation --mem_mb 8000 --output-spaces fsaverage5 \
--participant_label 30000

```

**Running fmriprep with Freesurfer only**

```
export FS_LICENSE=/Users/memlab/license.txt

fmriprep-docker /Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS \
/Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS/derivatives \
participant -w /Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS/derivatives \
--notrack --ignore slicetiming -v --skip_bids_validation --mem_mb 8000 --anat-only --output-spaces fsaverage5 --anat-only \
--participant_label 30000

```
[Documentation available here](https://fmriprep.readthedocs.io/en/stable/)

## Documentation

After running preprocessing, please update the status in the AgingDataProgress.xlsx sheet on the Aging_DecMem Google Drive. \
Once *all* data has been fully preprocessed for a subject, delete their subject folder in the fmriprep_wf directory.