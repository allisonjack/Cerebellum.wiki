<div about="https://github.com/allisonjack/Cerebellum/" xmlns:cc="http://creativecommons.org/ns#">
These materials, by
<a property="cc:attributionName"
rel="cc:attributionURL" href="https://github.com/allisonjack/Cerebellum">
Allison Jack</a>,
are licensed under a
<a rel="license" href="https://creativecommons.org/licenses/by-nc-sa/4.0/">
Creative Commons Attribution-NonCommercial-ShareAlike License</a>.
</div>

# How to use SUIT

## Online Documentation
Documentation and download of the SUIT SPM toolbox, developed by J. Diedrichsen, available [here](http://www.icn.ucl.ac.uk/motorcontrol/imaging/suit.htm).

# SUIT workflow

This workflow assumes you have access to a high-performance computing cluster. Some of the steps are likely too resource-intensive to run without parallelization.

### 1. Convert to .nii

Convert skull-stripped anatomical image from .nii.gz to .nii using fslchfiletype.

`fslchfiletype NIFTI NIFTI/$ID/anat_brain.nii.gz SUIT/$ID/anat_brain_suit.nii`

`fslchfiletype NIFTI 70303_anat.nii.gz 70303_anat_suit.nii`

**Output**

* Skull-stripped anatomical image in .nii format: **anat_brain_suit.nii**

### 2. Set origin

Set origin of anatomical image to anterior commissure. (See video guide [here](https://www.youtube.com/watch?v=AwNJAUKLhqY)). 

#### Set origin using SPM/MATLAB

Do this by opening SPM in MATLAB using `spm fmri` and clicking "Display" on the GUI. Select your anat_brain_suit.nii file. Having manually moved the crosshair onto the anterior commissure, look at the crosshair position in mm. Swap the sign of the coordinates and input into the "right," "forward," and "up" fields. For example, if you found the AC at -1.2, 3.4, -5.6, you would enter 1.2, -3.4, and 5.6 into the right, forward, and up fields, respectively. Then, in the crosshair position "mm" field, type "0 0 0." Select "reorient images" and select the anatomical file. 

#### Set origin using FSL/BASH/R

Open a new csv file and call it desired_origin_coordinates_mm.csv. Set up four columns: ID, new.mm.x, new.mm.y, and new.mm.z

Open your T1 image(s) with a viewer (e.g., fsleyes). Find and record the current mm coordinate of the anterior commissure, along with the subject ID, in your csv file. 

You can now use [origin_set.sh](https://github.com/allisonjack/Cerebellum/blob/master/origin_set.sh) (which calls [sform_table.R](https://github.com/allisonjack/Cerebellum/blob/master/sform_table.R)) to set the origin of your images.

**Output**

* Anatomical image with origin set to AC: **anat_brain_suit.nii**

### 3. Crop & mask anatomical

Crop the anatomical and mask the cerebellum with `suit_isolate`. 

The basic call:

`suit_isolate('anat_brain_suit.nii', 'bb', [-76,76;-120,-6;-90,15])`

Note the bounding box values ('bb') may require adjustment.

If you are working on a cluster with Slurm, you can run [suit_isolate.m](https://github.com/allisonjack/Cerebellum/blob/master/suit_isolate.m) via an sbatch call to [suit_isolate.sbatch](https://github.com/allisonjack/Cerebellum/blob/master/suit_isolate.sbatch) (see comments within file).

#### suit_isolate_seg

The new and improved isolation algorithm can only be used in SPM12. 

If you are working on a cluster with Slurm, you can run [suit_isolate_seg.m](https://github.com/allisonjack/Cerebellum/blob/master/suit_isolate_seg.m) via an sbatch call to [suit_isolate_seg.sbatch](https://github.com/allisonjack/Cerebellum/blob/master/suit_isolate_seg.sbatch) (see comments within file).

**Output**
  
* Cropped anatomical image: **c_anat_brain_suit.nii**
* Cerebellar mask: **c_anat_brain_suit_pcereb_corr.nii**

### 4. Correct cerebellar mask

Open the cropped image and mask using fsleyes:

`fsleyes c_anat_brain_suit c_anat_brain_suit_pcereb_corr -cm Red -a 30`

Documentation for fsleyes can be found[here](https://users.fmrib.ox.ac.uk/~paulmc/fsleyes/userdoc/latest/). Your c_anat_brain_suit.nii image will be your base image, and c_anat_brain_suit_pcereb_corr.nii will be the overlay. In the GUI, you can change the color of the overlay by clicking on it in the overlay list at the bottom of the application and then choosing the color from the dropdown menu at top right. Transparency can be adjusted using the opacity slider at the top of the application. 

First, make a copy of the cerebellar mask to work on. Select the c_anat_brain_suit_pcereb_corr image in the overlay list at the bottom of the screen. Go to Overlay > Copy. In the dialog box that appears, select "Copy display properties." Select the new mask that appears (c_anat_brain_suit_pcereb_corr_copy). In the window at top left of the application you can change the name of the mask. Change the file name to "c_anat_brain_suit_pcereb_corr_manual." 

Go to Tools > Edit Mode. You can use the pencil and eraser icons to add to or remove parts of the mask. You can control how large your pencil/eraser tool is by adjusting the selection size (larger number: more voxels affected). Be sure to save your work regularly. 

When you are satisfied with your corrected mask, close fsleyes and convert to correct filetype: `fslchfiletype NIFTI c_anat_brain_suit_pcereb_corr_manual cerebellar_mask.nii`. 

**Output**

* Corrected cerebellar mask: **cerebellar_mask.nii**

### 5. Register cropped anatomical into SUIT template space

Use suit_normalize to normalize the cropped, masked anatomical into SUIT space.

The basics:

`suit_normalize('c_anat_brain_suit.nii', 'mask', 'cerebellar_mask.nii');`

The Slurm-compatible version:
Call [suit_normalize.m](https://github.com/allisonjack/Cerebellum/blob/master/suit_normalize.m) via [suit_normalize.sbatch](https://github.com/allisonjack/Cerebellum/blob/master/suit_normalize.sbatch).

**Output**

* Anatomical image in SUIT space: **wsuit_mc_anat_brain_suit**
* Deformation matrix: **mc_anat_brain_suit_snc.mat**

### 6. Prestatistics processing

Run prestatistics processing with no smoothing and registration from functional to highres but not to standard. The main structural image entered on the registration tab should be the anat_brain_suit.nii file with the origin set to the anterior commissure.

**Output**

* Preprocessed 4D functional data: **filtered_func_data.nii.gz**
* Transformation matrix: **reg/example_func2highres.mat**
* High resolution image: **reg/highres.nii.gz**

### 7. Split 4D data into 3D slices

Split the filtered_func_data.nii.gz file generated by prestatistics processing along the time dimension. This allows resource-intensive registration processes to be run in parallel. 

The basic call:
`fslsplit $INPUT $FILTDIR/filtered_func_data_ -t`

Just a loop:
[fslsplit.sh](https://github.com/allisonjack/Cerebellum/blob/master/fslsplit.sh)

For use with Slurm:
(Not written yet, sorry.)

**Output**

* Preprocessed 3D functional data: **filtered_func_data_0143.nii.gz**

### 8. Register functional slices into anatomical space.

Register each filtered_func volume to high-resolution anatomical space using flirt.

The basics:

    STUDYDIR=/PATH_TO_YOUR_DIRECTORY/USERNAME/STUDYNAME
    FEATDIR=$STUDYDIR/ANALYSIS/PRESTATS_SUIT/$ID/${ID}.feat
    SUITDIR=$STUDYDIR/ADULT/SUIT/$ID
    FILTDIR=$SUITDIR/FILTERED_FX

    MAT=$FEATDIR/reg/example_func2highres.mat
    REF=$FEATDIR/reg/highres.nii.gz

    #example volume number, zero-padded
    i=0047

    FX=$FILTDIR/filtered_func_data_${i}.nii.gz
    FXTEMP=$FILTDIR/filtered_func_highres_${i}_temp.nii.gz

    flirt -in $FX -applyxfm -init $MAT -out $FXTEMP -paddingsize 0.0 -interp trilinear -ref $REF
    fslchfiletype NIFTI $FXTEMP $FILTDIR/filtered_func_highres_${i}.nii

    rm $FXTEMP

With a loop over volumes (not ideal!): [func2highres_pipeline.sh](https://github.com/allisonjack/Cerebellum/blob/master/func2highres_pipeline.sh).

For Slurm: call [func2highres.sbatch](https://github.com/allisonjack/Cerebellum/blob/master/func2highres.sbatch) with something like 

`sbatch --array=0-279 func2highres.sbatch` 

for a dataset with 280 volumes.

**Output**

* Preprocessed 3D functional data in anatomical space: **filtered_func_highres_XXXX.nii**

### 9. Reslice functional slices into SUIT space. 

Use suit_reslice to reslice the functional image from anatomical space into SUIT space, using the deformation matrix found in step 5. Call reslice_louise.m on the cluster using a jobfile (see example_reslice_job) and a SimpleQueue call: `SimpleQueue gen 4.1 USERNAME reslice1 job1 > job1.pbs` Split the jobfiles into manageable chunks--10-12 lines/subjects.

**Output**

* Preprocessed 3D functional data in SUIT space: **wcmfiltered_func_highres_0143.nii**

### 10. Re-merge functional slices and register mean functional to high-res.

Use mergeFX_flirtmeanFX.sh (`source ~/.bashrc; cd /PATH_TO_DIRECTORY/SCRIPTS/; ./mergeFX_flirtmeanFX.sh -I IDNUMBER`) to merge the 3D functional slices in SUIT space back into a 4D image, and to register the mean_func image from the prestatistics FEAT directory into high-resolution anatomical space.

**Output**

* Preprocessed 4D functional data in SUIT space: **filtered_func_suit.nii.gz**
* Mean functional image in high-resolution anatomical space: **mean_func_highres.nii**

### 11. Reslice mean functional image into SUIT space.

Use reslice_meanfx.m to reslice the mean_func image into SUIT space. This is necessary because the mean_functional image is used during smoothing.

**Output**

* Mean functional image in SUIT space: **wcmmean_func_highres.nii**

`fslchfiletype NIFTI_GZ wcmmean_func_highres.nii mean_func_suit.nii.gz`

### 12. Smooth the preprocessed functional image

Use FSL's SUSAN (suit_smooth.sh) to spatially smooth the 4D functional image in SUIT space. This is necessary for prewhitening to run correctly in the level one statistics + poststatistics analysis. 

Note, if you encounter a segfault at this stage your image may contain NaN's. You can check if an image contains NaN's with:

`fslmaths $INPUT -nanm ${INPUT}_nanm; fslview ${INPUT}_nanm -l Red`

Which will allow you to see NaN voxels highlighted in red. This can be fixed by converting the NaN's to 0's:

`fslmaths $INPUT -nan $INPUT`

**Output**

* Preprocessed, smoothed functional data in SUIT space. **filtered_func_suit_smooth.nii.gz**

### 13. Run statistics + post-statistics at level one

Enter the filtered_func_suit_smooth.nii.gz file as your data file, and turn off all registration. 

**Output**

* Full level one feat directory, including-->  
* Contrast of parameter estimates image for contrast 3: **stats/cope3.nii.gz**
* Variance (error) image for contrast 3: **stats/varcope3.nii.gz**

### 14. Prepare to run higher-level analysis

Merge cope and varcope images along the 4th dimension. (See fslmerge.sh). Use the FSL GUI > Misc > GLM Setup to create the necessary design files for your higher-level analysis. Make sure the merging of the statistics images matches the order in which you enter participants' information into the design file. Create a directory in which you keep your design files, 4D statistics files, a 2mm^3 resolution SUIT cerebellar mask and a 2mm^3 resolution SUIT template image.

**Output**

* 4D COPE image: **cope3_4D.nii.gz**
* 4D VARCOPE image: **varcope3_4D.nii.gz**
* SUIT mask: **SUIT_2mm_mask.nii.gz**
* SUIT image: **SUIT_2mm.nii.gz**
* Design matrix: **design.mat**
* Design contrast: **design.con**
* Design groups: **design.grp**

### 15. Run higher-level analysis

Use FSL's `flameo` to run higher-level analysis since registration was not set at level one. (See "example_flameo_job"). Then run `easythresh` to perform cluster thresholding correction on the resulting statistical images:

`easythresh zstat1 ../SUIT_2mm_mask.nii.gz 2.3 0.05 ../SUIT_2mm.nii.gz zstat1_Age --mm`

Run `cluster` to get local maxima:

`cluster --in=thresh_zstat1_Age.nii.gz --thresh=2.3 --olmax=lmax_zstat1_Age.txt`

**Output**

* Full statistics output directory, including z-statistic images: **zstat1.nii.gz**
* Thresholded statistics images: **thresh_zstat1_Age.nii.gz**
* Cluster masks: **cluster_mask_zstat1_Age.nii.gz**
* Cluster peak tables: **cluster_zstat1_Age.txt**
* Cluster local maxima tables: **lmax_zstat1_Age.txt**

### 16. Flatmap visualization

This step requires spm12. Convert thresholded statistics images from .nii.gz to .nii using fslchfiletype, then use the SUIT toolbox in MATLAB for the following steps:

`spm fmri`

`Data=suit_map2surf('TD_for_flatmap.nii','space','SUIT','stats',@minORmax);`

`suit_plotflatmap(Data,'threshold',2.3,'cscale',[2.3 5],'cmap',hot);`

### 17. Loss map

`cat IDs.txt | while read -r ID || [[ -n "$ID" ]]; do fslmaths ${ID}_mean_fx -binv -mas SUIT_2mm_mask.nii.gz ${ID}_loss; done`

### 18. VBM workflow 

(Local version of workflow for time being. Will post updates optimized for cluster computing when I get out of the pilot data phase.)

Segment cropped anatomical image in spm. Copy the pcereb mask `cp c_anat_brain_suit_pcereb.nii c_anat_brain_suit_pcereb_corr.nii` to work on so you don't end up overwriting masks in the wrong directory like an idiot. Correct the cropped GM image in fsleyes.

`fsleyes c_anat_brain_suit.nii c1c_anat_brain_suit.nii -cm Blue-LightBlue c_anat_brain_suit_pcereb_corr.nii -cm Red -a 25` 

Make a corrected, cerebellar-masked GM probability image:

`fslmaths c1c_anat_brain_suit.nii -mas c_anat_brain_suit_pcereb_corr.nii GM_prob`

Find the transformation from native to SUIT space:

`suit_normalize('c_anat_brain_suit.nii', 'mask', 'c_anat_brain_suit_pcereb_corr.nii')`

Reslice the GM probability image into SUIT space:

`suit_reslice('GM_prob.nii', 'mc_anat_brain_suit_snc.mat')`

Here we adapt the fslvbm_3_proc code so we can use randomise for statistical inference:

    #!/bin/bash

    #merge individual GM probability images in the -t dimension, take mean across -t dim, thresh
    #above 0 and binarize to create a merged 4D mask

    STUDYDIR=/Users/allisonjack/Documents/CDD_R01/SUIT

    cat $STUDYDIR/SUIT_IDs.txt | while read ID || [ -n "$ID" ]; do
      INPUT=$STUDYDIR/$ID/wcmGM_prob.nii
      printf "$INPUT " >> $STUDYDIR/gm_merg_tmp.txt
    done

    GMIN=$(cat $STUDYDIR/gm_merg_tmp.txt)

    fslmerge -t GM_merg $GMIN
    fslmaths GM_merg -Tmean -nan -thr 0.01 -bin GM_mask -odt char

    #smooth with FWHM kernel of 4mm
    # to get sigma: 4/2.3548 = 1.698658

    fslmaths GM_merg -s 1.698658 GM_merg_FWHM_4mm

    rm $STUDYDIR/gm_merg_tmp.txt


