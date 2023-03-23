# Transforming ROIs across trials (Bunwarpj)
Under many experimental conditions, the brain sample has non-linear deformation across trials. Hence it is necessary to transform the ROIs according to the deformations across each trials.

The Bunwarpj feature make use of the [bUnwarpJ](https://imagej.net/plugins/bunwarpj/) for computing the transformations based on anatomy images of trials. Therefore, we need to have Fiji and bUnwarpJ installed.

<this has changed>
Then we need to set the paths in neuRoi that points to the bUnwarpJ plugin. To do this, open neuRoi/+Buwnarpj/getImageJPaths.m and modify the imagejPaths variable according to the location where Fiji and bUnwarpJ is installed.

Before starting the Bunwarpj feature, we may want to select only a subset of trials to compute the transformation. To do this, please refer to [Select trials for processing](#### Select trials for processing).

# Run BunwarpJ
Now we can start the Bunwarpj feature. First, go to the Non-rigid inter trial registration panel in neuRoi main GUI. In the text box, type in the transformation name. This is the name of the subfolder where the computed transformation is stored. Next, select the reference trial in the drop down menu. This will the template trial that other trials are aligned to. If the contrast of the anatomy images is not good, you could choose contrast enhancement method, CLAHE or Histogram equalization to enhance the contrast before computing the transformation. Then click "Calculate Bunwarpj". NeuRoi will start to compute the transformations.

## BunwarpJ parameters
The GUI allows to modify different preprocessing setting and parameters for the BunwarpJ transformation
* SIFT: add descrioption
* Histogram equal.: add descrioption 
* CLAHE: add descrioption
* TransformationGridStart/TransformationGridEnd: add descrioption

### recommendations:
* use CLAHE even if the anatomy images have used CLAHE already (without weird distortions have been observed on "remote" trials (distant in time to reference trial)), this worked even better than using histogram equalization

# Inspect and Edit ROIs in the trial stack
TODO apply transformation before inspection

After the computation finishes, select the transformation name in the drop down menu and click "Inspect tirals". A trial stack GUI will pop up and we could inspect and edit the ROIs in the stack of trials.

BunwarpJ GUI allows subset of ROI edits:
* add ROIs to an individual trial
* add ROIs to the stack with transformation
* move ROIs in an individual trial
* delete ROIs in an individual trial
* delete ROIs in the stack

the same commands as described in [Keyboard & Mouse Commands](https://github.com/fmi-basel/neuRoi/wiki/User-manual:-Drawing-or-Correcting-ROIs-Manually) apply

# Export ROI maps
For downstream usage of the transformed ROI maps export the ROIs: press the "Export rois" button in the XXX GUI. This will create a subfolder labelled with the currently loaded transformation name in the folder in which the reference trial is stored -> clearfullfile(myexp.resultDir, 'roi', <'planexx'>, <transformationName>). The subfolder contains a mat file for each trial storing the corresponding roiArray.For downstream usage of the transformed ROI maps export the ROIs: press the "Export rois" button in the XXX GUI. This will create a subfolder labelled with the currently loaded transformation name in the folder in which the reference trial is stored -> clearfullfile(myexp.resultDir, 'roi', <'planexx'>, <transformationName>). The subfolder contains a mat file for each trial storing the corresponding roiArray.


