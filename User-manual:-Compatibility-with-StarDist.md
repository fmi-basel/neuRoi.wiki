# Compatibility with StarDist
Generating Groundtruth for training StarDist
export maps
export masks

# Generating StarDist predictions

Since StarDist can make predictions based on RGB images, we make use of the three RGB channels to contain information of the anatomy, dF/F and local correlation maps.

To generate such an RGB image for a trial, first open the trial by double-clicking the trial entry. Then make sure the required maps in this trial are computed. This can be done either by setting `myexp.mapsAfterLoading = {'response', 'responseMax', 'localCorrelation'};` or by clicking the `add map` buttons manually.

``` matlab
trial = myexp.getCurrentTrial();
rgbDir = myexp.getDefaultDir('df_rgb');
if ~exist(rgbDir, 'dir')
    mkdir(rgbDir);
end
rgbSubdir = myexp.appendPlaneDir(rgbDir, myexp.planeNum);
if ~exist(rgbSubdir, 'dir')
    mkdir(rgbSubdir)
end
mapTypeList = {'anatomy','response','localCorrelation'};
mapDataList = trial.getMapDataList(mapTypeList);
fileName = sprintf('merged_%s.tif',trial.fileBaseName);
filePath = fullfile(rgbSubdir,fileName);
imwrite(mapDataList,filePath);

```
Next, we will use the RGB image as input to the trained StarDist Model to generate prediction of neurons.
To do this, we need to run stardist_pred/predict_mergedRGB.py in a python environment where StarDist is properly installed.

This is currently not implemented directly in neuRoi in MATLAB, but the following code can print the command to run python with corresponding input parameters.

``` matlab
maskDir = myexp.getDefaultDir('stardist_mask')
if ~exist(maskDir,'dir')
    mkdir(maskDir)
end
maskSubdir = myexp.appendPlaneDir(rgbDir, myexp.planeNum);
if ~exist(maskSubdir,'dir')
    mkdir(maskSubdir)
end
stardistCmd = sprintf('python predict_mergedRGB.py %s %s',...
                      rgbSubdir, maskSubdir)
disp(stardistCmd)
```

# Import StarDist prediction as ROIs
After generating the ROI mask with StarDist, we can import it into neuRoi and modify the ROIs manually.
To import the ROIs, open the trial by double-clicking the corresponding trial name. In the trial window, click File menu > Import ROIs from mask. The choose the TIF file of the mask image, click Okay. The ROIs should be imported into the current trial.

After modifying the ROIs, click File menu > Save ROis, to save the ROIs in the neuRoi format.