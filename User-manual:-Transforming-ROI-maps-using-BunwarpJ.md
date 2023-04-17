# Transforming ROIs across trials (Bunwarpj)

Under many experimental conditions, the brain sample has non-linear deformation across trials. Hence it is necessary to transform the ROIs according to the deformations across each trial.

The Bunwarpj feature makes use of the [bUnwarpJ](https://imagej.net/plugins/bunwarpj/) for computing the transformations based on anatomy images of trials. Therefore, we need to have Fiji and bUnwarpJ installed, and the search path of their executables needs to be exposed to NeuROI via a config: Adjust the Path setting in the [example config](https://github.com/fmi-basel/neuRoi/blob/master/example_config.ini) according to your setup) and save it as config.ini in the same folder.

Before starting the Bunwarpj feature, we may want to select only a subset of trials to compute the transformation. To do this, please refer to [Select trials for processing](https://github.com/fmi-basel/neuRoi/wiki/User-manual:-Trial-stack#select-trials-for-processing).

## Run BunwarpJ

Now we can start the Bunwarpj feature. First, go to the Non-rigid inter trial registration panel in neuRoi main GUI. In the text box, type in the transformation name. This is the name of the subfolder where the computed transformation is stored. Next, select the reference trial in the drop-down menu. Adjust the ROI identifier if needed. This will be the template trial that other trials are aligned to. If the contrast of the anatomy images is not good, you could choose contrast enhancement method, CLAHE or Histogram equalization to enhance the contrast before computing the transformation. Then click "Calculate Bunwarpj". NeuRoi will start to compute the transformations.

## BunwarpJ parameters
![BunwarbJDoc_edited](https://user-images.githubusercontent.com/15244500/232586563-cff2e40c-5114-4f2d-8911-310c1f627a6e.png)


The GUI allows modifying different preprocessing settings and parameters for the BunwarpJ transformation:

* SIFT: automated landmark calculation
* Histogram equal.: apply histogram equalisation before calculation of BunwarbJ transformation
* CLAHE: apply CLAHE before calculation of BunwarbJ transformation. Some [CLAHE parameters](https://ch.mathworks.com/help/images/ref/adapthisteq.html) can be adjusted through the settings button next to the checkbox menu.
* TransformationGridStart/TransformationGridEnd: TODO

### Recommendations:

Using CLAHE generally helps even if the anatomy images have used CLAHE already (without second CLAHE weird distortions have been observed for trials distant in time to the reference trial). This worked even better than using histogram equalization.

## Inspect and Edit ROIs in the trial stack
![BunwarbJDoc_parameterdisplay_edited](https://user-images.githubusercontent.com/15244500/232594256-18d6e04a-96d5-4d00-9e74-004de673c226.png)

After the computation finishes, select the transformation name in the drop-down menu and click "Inspect trials". A trial stack GUI will pop up. To modify ROIs, enable the checkbox "movable ROIs" at the top of the GUI. Browsing through the trials will be faster if this checkbox is disabled.

![image](https://user-images.githubusercontent.com/15244500/227893126-52434174-0f0e-4ac7-8c96-8f3d936c107e.png)

BunwarpJ GUI allows a subset of ROI edits:

* addition ROIs to an individual trial
* addition ROIs to the stack with transformation
* movement ROIs in an individual trial
* deletion of ROIs in an individual trial
* deletion of ROIs in the stack

The same commands as described in [Keyboard & Mouse Commands](https://github.com/fmi-basel/neuRoi/wiki/Drawing-or-Correcting-ROIs-Manually) apply.

Save updates to the ROImap by pressing the "Save rois" at the left of the GUI. This will store the updated ROI map in a mat file without overwriting the original ROI map computed by BunwarbJ. When inspecting ROI maps in another session after clicking "Inspect trials", a prompt will allow you to load the original or the updated ROI map.

# Export ROI maps
For downstream usage of the transformed ROI maps export the ROIs, press the "Export rois" button in the trial stack GUI. This will create a subfolder labelled with the currently loaded transformation name in the folder in which the reference trial is stored, i.e. ~ fullfile(myexp.resultDir, 'roi', <'planexx'>, <'transformationName'>). The subfolder contains a mat file for each trial storing the corresponding roiArray.


