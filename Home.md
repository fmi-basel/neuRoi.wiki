Welcome to the neuRoi wiki!

### Pre-processing


First run preprocess.m for data preprocessing.
#### Create the experiment data structure from raw data
Specify meta data of the experiment -- expInfo
paths for trials
directory to save

#### Subtract scan pattern
#### Motion correction within a trial
Subsample
Save experiment




### Draw ROIs manually
import map from file

ROIs
load ROIs
save ROIs


Keyboard short cuts
Switch maps
q 1st map
w 2nd map
e 3rd map

ROI
f draw freehand ROI
d delete ROI

Pan and zoom
shift+drag pan
= or 2 zoom in
- or 1 zoom out
ctrl+1 zoom out to original level

### Compatibility with StarDist

 Then run extract_time_trace.m to draw ROIs manually and extract time traces.
This work-flow will soon be integrated in a guided procedure in GUI.
### Trial stack
Deforming ROIs across trials

### Extracting time traces