## Creating an ROI Mask Using AFNI

1. **Create new folder** for masks
2. **Navigate to your new folder** containing the copied underlay image
3. **Create a copy** of the underlay image for the mask:
```
	mri_convert  /home/data/madlab/surfaces/{experiment}/{sub ID}/mri/brainmask.mgz   brainmask.nii.gz
```

4. **Open AFNI** by typing **"afni"** in terminal
5. Open the **"Define Datamode ->"** menu, then click **"Plugins"**
	* Select **"Draw Dataset"** from the drop-down menu
6. If you are _making the mask for the first time_, make sure the **"Copy Dataset" box above is yellow** and the **drop-down to the right says "zero"**. 
	* _This will create a matrix of zeros on which you will trace your mask_
7. Click **"Choose dataset for copying"**, then **select the structural image**
	* **Double-click the file name**, then hit **"Set"**
	* _The new file will bear the word "COPY-" plus the name of the original file_
8. Immediately **exit AFNI** and **rename the new copy** according to your intended mask region:
	* e.g. "lh_caudate_anat_mask.nii.gz"
9. **Open AFNI** and again **set the underlay** as the original structural image
10. Open the **"Define Datamode ->"** menu, then click **"Plugins"**
	* This time, make sure to **uncheck the "Copy Dataset" option**
11. Click on **"Choose dataset to change directly"** and **select your newly named matrix** of zeros
	* **Double-click the file name**, then hit **"Set"**
	* Ensure **"Value" on the AFNI Editor [A] is set to "1"**
	* _DO NOT HIT "DONE" ON THE CURRENT WINDOW TITLED "AFNI Editor [A]". Doing so will close the editor function and you will not be able to access the pen function!_
12. **Click on "Underlay"**, then **select the structural image**
	* Double-click on name, then "Set"
13. **Click on "Overlay"**, then **select the newly named copy**
	* Make sure **"See Overlay" is yellow** (_or it won't be displayed_)
	* _**You are now finally ready to begin drawing your masks!**_
14.	Of the three views, **select the window** that allows you the best view of the region you wish to mask
	* **Enlarge the window** for ease of viewing by **clicking the bottom right corner and dragging diagonally** 
	* _The bar below the image represents the number of slices in the volume (~255) and serves as a way to keep track of where you are in space. Drag the gray boxes or use the arrow keys to navigate_
15.	On the **right side of the window**, you'll see options:
	* Adjusting the **color overlay opacity** will help you apply the borders of the masked area properly
	* You must **select the "pen" option** to begin drawing on the image
16.	Cycle through the slices until you are finished, then **click "Save" on the AFNI Editor [A] window**