Welcome to the neuRoi wiki!




### Create an experiment
To analyze the data recorded from an experiment, we will first create an NrModel instance containing all necessary metadata of the experiment.

```matlab
rawDataDir = '/directory/to/raw/data/';
rawFileList = {'trial01.tif', 'trial02.tif', 'trial03.tif'};
resultDir = '/directory/to/save/results/';
expInfo.name = 'example-experiment';
expInfo.frameRate = 30;
expInfo.nPlane = 4;

myexp = NrModel('rawDataDir',rawDataDir,...
                'rawFileList',rawFileList,...
                'resultDir',resultDir,...
                'expInfo',expInfo);

```
* `rawDataDir` is the directory that contains the raw image files.
* `rawFileList` is the list of raw image filenames. Note that this should be a realative path with respect to `rawDataDir`, instead of the abosolute path.
* `resultDir` is the directory where the analysis results will be stored.
* `expInfo` is a structure containing metadata of the experiment. The required fields are:
  * `name` is the name of the experiment
  * `frameRate` is the frame rate (frames/second) of the image files. For multiplane imaging withe setup A, this should be the total frame rate for all planes. The frame rate for each plane will be `frameRate/nPlane`
  * `nPlane` is the total number of planes imaged in each trial. For single-plane imaging, nPlane is 1. For multiplane imaging with setupA, this should be the same as the number of planes in fastZ configuration in ScanimageB.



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
Open an experiment

Open a trial

* maps
anatomy
dF/F map
maximum dF/F map
local correlation map
import additional maps


Load ROIs

add ROIs
delete ROIs
move ROIs
redraw ROIs







Save ROIs




### Compatibility with StarDist
Generating Groundtruth for training StarDist
export maps
export masks

Generating StarDist predictions


Import StarDist prediction as ROIs


### Trial stack
### Deforming ROIs across trials

### Extracting time traces
 Then run extract_time_trace.m to draw ROIs manually and extract time traces.

### Customizing for experiment setups
