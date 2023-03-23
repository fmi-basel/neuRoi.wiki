### Pre-processing
There are several options to pre-process the image files before creating ROIs. These include
* Scan pattern subtraction
* Rigid motion correction within a trial
* Subsampling
* Compute anatomy
* Rigid motion correction between trials
To pre-process the trials, we can call the function `NrModel.processRawData()` with the corresponding parameters specified.

#### Scan pattern subtraction
For a resonance scanning setup, e.g. setupA, it is recommended to subtract the pattern caused by the scanner. The parameters for scan pattern subtraction are

``` matlab
subtractScan % If true, do scan pattern subtraction
noSignalWindow % An 2-element array specifying the range of frames used to compute
% the scan pattern. This range should ideally contain no signals from the imaged
% sample and should have the photomultiplier (PMT) not yet switched on.
% For example setting noSignalWindow to [1, 20], it will take the range from
% the 1st frame to the 20th frame for computing the template in each trial.
% For a multiplane experiment, we need to divide this range by nPlane. For example
% for 4-plane imaging, the no-signal frame range is 1 to 20 for all planes.
% Then the noSignalWindow should be specified as [1, 20/4], since each plane
% only has 5 no-signal frames.
```
#### Rigid motion correction within a trial
When the biological sample is not stable during a trial, it is sometimes necessary to correct the motion of sample frame by frame. In neuRoi there is an option to do motion correction by registering each frame to a template frame and translate each frame in x and y accordingly.

Whether to perform motion correction within trial is controlled by the following parameter.
``` matlab
motionCorr % If true, do motion correction whithin each trial

```
Note that this currently only works for single-plane trials, multi-plane is not yet implemented.
#### Subsampling
Subsample
binParam.trialOption = struct('process',true,'noSignalWindow',[1 4]);
scan pattern subtraction

binParam.shrinkFactors = [1, 1, 2];
binParam.depth = 8; % uint8 or uint16 integer depth for the resulting binned image


#### Compute anatomy

#### Rigid motion correction between trials
            addParameter(pa,'computeAnatomy',true);


Save experiment


#### Folder structure of an experiment
* Raw data folder

* Result folder
experiment_<name>.mat
anatomy

alignment
df_rgb
response_map
roi
stardist_mask
time_trace



### Pre-processing


#### Subtract scan pattern
#### Motion correction within a trial
Subsample
Save experiment
