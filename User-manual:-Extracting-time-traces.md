## Open a preconfigured  experiment
```
% load the experiment configuration as NrModel object
foo = load(<path_to_experiment_mat>);
myexp = foo.self;

% Open neuRoi GUI
myexp.planeNum = 3; % the plane number to open a trial, can also be modified in the GUI later
mycon = NrController(myexp);
```

## Create a List of ROI maps to Extract Time Traces
If BunwarpJ has been used the transormed ROI maps need to be [exported](https://github.com/fmi-basel/neuRoi/wiki/User-manual:-Transforming-ROI-maps-using-BunwarpJ#export-roi-maps) for individual trials first.

```
myexp.alignToTemplate = false; % If you use BUnwarpJ, set alignToTemplate to false, as it is currently incompatible with the rigid alignment
myexp.trialOptionRaw = struct('process',true,...
                              'noSignalWindow',[1 6]); % Options to load each trial during time trace extraction
planeNum = myexp.planeNum
planeString = NrModel.getPlaneString(planeNum);

transformationName = <transformation_name>; %  TO MODIFY The transfmation name for the exported ROIs from BUnwarpJ
roiSubDir = fullfile(myexp.roiDir,planeString,transformationName);

prefix = '';
appendix = '_RoiArray_upd';
ext = 'mat';

fileIdxList = 1:length(myexp.rawFileList); % The indices of the trials to extract time trace from (can be modified if you only want to extract a subset of trials)
roiFileNameList = cellfun(@(x) iopath.modifyFileName(x,prefix,appendix,'mat'),...
    myexp.rawFileList(fileIdxList),'UniformOutput',false);
roiFileList = cellfun(@(x) fullfile(roiSubDir, x), ...
                      roiFileNameList,'UniformOutput',false); % The ROI files for the trials corresponding to the file indices specified in fileIdxList
disp(roiFileList)
```

## Extract & Store Time Traces 
Following command will extract time traces for all ROIs and all trials for a given plane. It will store the results in a subfolder of your NeuROI experiment, i.e. myexp.resultDir, 'time_trace', <'planexx'>. For each trial a mat file is saved containing a struct with 4 fields: timeTraceMat (matrix, nROIs × nTimeframes), roiArray (RoiFreehand, 1×nROIs), roiFilePath (string, path to ROI mask used for time trace extraction) and rawFilePath (string, path to raw data used for time trace extraction).
```
plotTrace = true;
myexp.extractTimeTraceBatch(fileIdxList, ...
                            roiFileList,planeNum, ...
                            plotTrace);  
```
