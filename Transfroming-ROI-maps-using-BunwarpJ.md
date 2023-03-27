# Transforming ROIs across trials (Bunwarpj)
Under many experimental conditions, the brain sample has non-linear deformation across trials. Hence it is necessary to transform the ROIs according to the deformations across each trials.

The Bunwarpj feature make use of the [bUnwarpJ](https://imagej.net/plugins/bunwarpj/) for computing the transformations based on anatomy images of trials. Therefore, we need to have Fiji and bUnwarpJ installed and the search parh of their executables needs to be exposed to NeuROI via an config (modify the [example config](https://github.com/fmi-basel/neuRoi/blob/master/example_config.ini) according to your setup).

Before starting the Bunwarpj feature, we may want to select only a subset of trials to compute the transformation. To do this, please refer to [Select trials for processing](#### Select trials for processing).

# Run BunwarpJ
Now we can start the Bunwarpj feature. First, go to the Non-rigid inter trial registration panel in neuRoi main GUI. In the text box, type in the transformation name. This is the name of the subfolder where the computed transformation is stored. Next, select the reference trial in the drop down menu. Adjust the ROI identifier  if needed. This will the template trial that other trials are aligned to. If the contrast of the anatomy images is not good, you could choose contrast enhancement method, CLAHE or Histogram equalization to enhance the contrast before computing the transformation. Then click "Calculate Bunwarpj". NeuRoi will start to compute the transformations.

## BunwarpJ parameters
The GUI allows to modify different preprocessing setting and parameters for the BunwarpJ transformation
* SIFT: add description
* Histogram equal.: apply histogramm equalisation before calculation of BunwarbJ transformation
* CLAHE: apply CLAHEbefore calculation of BunwarbJ transformation. Some  [CLAHE parameters](https://ch.mathworks.com/help/images/ref/adapthisteq.html) can be adjusted through the settings button next to the check box menue. 
* TransformationGridStart/TransformationGridEnd: TODO

### recommendations:
* using CLAHE generally helps even if the anatomy images have used CLAHE already (without second CLAHE weird distortions have been observed for trials distant in time to reference trial. This worked even better than using histogram equalization

# Inspect and Edit ROIs in the trial stack
![image](https://user-images.githubusercontent.com/15244500/227886735-da97dc7e-a06d-4c54-8813-429f89881af8.png)

After the computation finishes, select the transformation name in the drop down menu and click "Inspect trials". A trial stack GUI will pop up. To modify ROIs enable the check box "movable ROIs" at the top of the GUI. Browsing through the trials will be faster if this checkbox is disabled.

BunwarpJ GUI allows subset of ROI edits:
* add ROIs to an individual trial
* add ROIs to the stack with transformation
* move ROIs in an individual trial
* delete ROIs in an individual trial
* delete ROIs in the stack

The same commands as described in [Keyboard & Mouse Commands](https://github.com/fmi-basel/neuRoi/wiki/Drawing-or-Correcting-ROIs-Manually) apply.

Save updates to the ROImap by by pressing the "Save rois" at the left of the GUI. This will store the updated ROI map in a mat file without overwriting the original ROI map cumputed by BunwarbJ. When inpecting ROI maps in another session after clicking "Inspect trials" a prompt will allow you to load the original or the updated ROI map.

# Export ROI maps
For downstream usage of the transformed ROI maps export the ROIs: press the "Export rois" button in the XXX GUI. This will create a subfolder labelled with the currently loaded transformation name in the folder in which the reference trial is stored (-> fullfile(myexp.resultDir, 'roi', <'planexx'>, <transformationName>)). The subfolder contains a mat file for each trial storing the corresponding roiArray.For downstream usage of the transformed ROI maps export the ROIs: press the "Export rois" button in the XXX GUI. This will create a subfolder labelled with the currently loaded transformation name in the folder in which the reference trial is stored -> clearfullfile(myexp.resultDir, 'roi', <'planexx'>, <transformationName>). The subfolder contains a mat file for each trial storing the corresponding roiArray.


