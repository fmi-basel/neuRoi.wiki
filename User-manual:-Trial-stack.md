# Trial stack
For an experiment with multiple trials, if the sample has deformation across trials, it is necessary to morph the ROI map to each trial, to correct for the deformation.

## Select trials for processing
Although an experiment contains many trials, we may need to select a subset of trials for processing. For this purpose, we can use the `selectedFileIdx` property of `NrModel`. Note that currently selecting trials is only possible programmatically. A GUI button for this will be introduced in the future version.

For example, the following code will allow us process only trial01 and trial03, instead of all 3 trials in the experiment.

``` matlab
% Creating an experiment
rawFileList = {'trial01.tif', 'trial02.tif', 'trial03.tif'};
expInfo = struct('frameRate', 30, 'nPlane', 1);
myexp = NrModel('rawDataDir', '/path/to/raw_data/',...
'rawFileList', rawFileList,...
'resultDir', '/path/to/result/',...
'expInfo', expInfo);

% Select trials
% The numbers in the list correspond to the indices of
% the selected trials in myexp.rawFileList
myexp.selectedFileIdx = [1, 2];
```
If `myexp.selectedFileIdx` is not set, by default all trials are selected.

The selection of trials will apply for getting a trial stack and extract time traces.

> **Notes for setup A users**
> For setup A users who does the odor stimulation experiment, there is a function in neuRoi that helps to sort the trials according to odor conditions. We can then based on the sorted table of trials, decide which trials to keep for further analysis.
``` matlab
 %% Get trial table
 % This step is to sort the raw data files according to odor conditions
 myexp.arrangeTrialTable();
 disp(myexp.trialTable)
 %% Remove the trials that you do not want to include in further analysis
 % Note that this step only removes the trials in the trial table.
 % It does not affect the rawFileList of the experiment
 removeIdx = [11, 12];

 if length(removeIdx)
     myexp.removeTrialFromTable(removeIdx);
     myexp.trialTable.trialNum = [];
     myexp.trialTable = batch.addTrialNum(myexp.trialTable);
end
disp(myexp.trialTable)

 %% After having a trial table with all trials we want to keep,
% select the corresponding trials in the experiment
myexp.selectedFileIdx = myexp.trialTable.fileIdx;

 ```

## Rigid alignment of Trials
TODO rigid alignment without Bunwarpj

**Important** If you are using the Bunwarpj feature to deform ROIs across trials, the rigid alignment will be performed automatically. It is recommended to not do rigid alignment outside Bunwarpj, or at least set `myexp.alignTrials = false` to avoid both shifting the trial movie and transforming the ROIs.

This confusing issue will be improved in the future version.