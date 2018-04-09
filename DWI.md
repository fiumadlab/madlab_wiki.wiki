## DTI PREP

## DWI Convert

In the next step we convert our .nrrd files to .nii files (fsl files). For the SEQTRD task, you would need to run this command after going to the following directory:

`/home/data/madlab/data/mri/seqtrd/7831##/dmri`

Where the number signs above will be different for each different participant.

The command is the following:

```DWIConvert --conversionMode NrrdToFSL --inputVolume dtiprep_nrrd/783125_dwi_QCed.nrrd --outputVolume 783125_dwi_QCed.nii.gz --inputDicomDirectory . --outputBValues bval_QCed --outputBVectors bvec_QCed --outputDirectory .```

This will convert the nrrd files to fsl files.  The file you will convert is the QCed.nrrd file or the QCed_VC.nrrd file depending on whether or not you did any censoring during the visual quality control step. If you didn’t just use the QCed.nrrd file (like the example above).

This tells the software to create an output volume called 783125_dwi_QCed.nii.gz in the directory that you will be running this command in (e.g., /home/data/madlab/data/mri/seqtrd/7831##/dmri).  It will output Bvalues and Bvectors that you should call bval_QCed and bvec_QCed respectively.  The period following --outputDirectory tells the software to save everything to the current directory.  The —inputDicomDirectory period is residual and doesn’t do anything but needs to be included in your script.

## BedPost X

## Probabilistic Tractography

## K-means Clustering