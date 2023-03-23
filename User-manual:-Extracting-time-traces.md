Open a preconfigured  experiment
```
% load the experiment configuration as NrModel object
foo = load(<path_to_experiment_mat>);
myexp = foo.self;

% Open neuRoi GUI
myexp.planeNum = 3; % the plane number to open a trial, can also be modified in the GUI later
mycon = NrController(myexp);
```

## Create a List of ROI maps to extract te time traces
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
```
plotTrace = true;
myexp.extractTimeTraceBatch(fileIdxList, ...
                            roiFileList,planeNum, ...
                            plotTrace);  
```
