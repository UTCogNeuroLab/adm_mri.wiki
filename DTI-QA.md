# DTI Quality Analysis

After running the dti preprocessing script, check that the diffusion tensor model reasonably fit the data.

* Go to /Volumes/schnyer/Aging_DecMem/Scan_Data/BIDS/derivatives/dtiprep
* Click and drag the file called **sub-*_dti_V1.nii.gz** into fsleyes
* In the upper left corner, change the Overlay data type to 3-direction vector image (Line). Zoom in and out of your data. You should see clear white matter pathways (eg. R to L (horizontal red lines at the corpus callosum)
* For more information see the [fsl practical](https://fsl.fmrib.ox.ac.uk/fslcourse/lectures/practicals/fdt1/index.html)