Welcome to the neuRoi wiki!


### Create an experiment

```matlab
myexp = NrModel('rawDataDir',rawDataDir,...
                'rawFileList',rawFileList,...
                'resultDir',resultDir,...
                'expInfo',expInfo);

```
For multiplane data generated from Friedrich lab setupA, expInfo.nPlane should be set to the number of planes for z-scanning.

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



An example script for creating an experiment is demos/create_experiment.m


### Pre-processing


Specify meta data of the experiment -- expInfo
paths for trials
directory to save

#### Subtract scan pattern
#### Motion correction within a trial
Subsample
Save experiment




### Draw ROIs manually


### Compatibility with StarDist

 Then run extract_time_trace.m to draw ROIs manually and extract time traces.
This work-flow will soon be integrated in a guided procedure in GUI.
### Trial stack
### Deforming ROIs across trials

### Extracting time traces

### Customizing for experiment setups
