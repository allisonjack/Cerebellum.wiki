### How to use SUIT

Documentation and download of the SUIT SPM toolbox available [here](http://www.icn.ucl.ac.uk/motorcontrol/imaging/suit.htm).

### SUIT workflow

1. Convert anatomical image from .nii.gz to .nii using fslchfiletype (see [gist](https://gist.github.com/allisonjack/f84c6f9ed7d71329a9ee)).

2. Set origin of anatomical image to anterior commissure. (See video guide [here](https://www.youtube.com/watch?v=AwNJAUKLhqY)). Do this by opening SPM in MATLAB using `spm fmri` and clicking "Display" on the GUI. Select your anat_brain_suit.nii file. Having manually moved the crosshair onto the anterior commissure, look at the crosshair position in mm. Swap the sign of the coordinates and input into the "right," "forward," and "up" fields. For example, if you found the AC at -1.2, 3.4, -5.6, you would enter 1.2, -3.4, and 5.6 into the right, forward, and up fields, respectively. Then, in the crosshair position "mm" field, type "0 0 0." Select "reorient images" and select the anatomical file.

3. Crop the anatomical and mask the cerebellum with `suit_isolate`. (See [gist](https://gist.github.com/allisonjack/12d7069bcbde0d368208)).

4. Open the cropped image and mask using fslview (see [gist](https://gist.github.com/allisonjack/e1d35f07f033f37798fa)). You can look at the documentation for fslview [here](http://fsl.fmrib.ox.ac.uk/fsl/fslview/). Your c_anat_brain_suit.nii image will be your base image, and c_anat_brain_suit_pcereb_corr.nii will be the overlay. In the GUI, you can change the color of the overlay by opening the information dialog box by clicking on the small "i" in the navy blue circle at the bottom of the application. Color options are listed under the "lookup table options". Transparency can be adjusted using the slider at the bottom of the application. To edit the cerebellar mask, select the c_anat_brain_suit_pcereb_corr image in the overlay settings box at the bottom of the screen. Unlock the mask by de-selecting the padlock checkbox. Access the editing tools by clicking on the pencil icon at the top. Save the corrected mask as "c_anat_brain_suit_pcereb_corr_manual".

5. Run first level analysis without smoothing; register the functional image to the high-resolution anatomical, but not the standard image.

6. 

How to adjust cerebellar masks created using <suit_isolate>