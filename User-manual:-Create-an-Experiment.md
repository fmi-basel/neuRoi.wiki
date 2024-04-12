# Create an experiment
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
> * `rawDataDir` is the directory that contains the raw image files.
> * `rawFileList` is the list of raw image filenames. Each image file corresponds to a trial. Note that these should be realative paths with respect to `rawDataDir`, instead of the abosolute ones.
> * `resultDir` is the directory where the analysis results will be stored.
> * `expInfo` is a structure containing metadata of the experiment. The required fields are:
>   * `name` is the name of the experiment
>   * `frameRate` is the frame rate (frames/second) of the image files. For multiplane imaging withe setup A, this should be the total frame rate for all planes. The frame rate for each plane will be `frameRate/nPlane`
>   * `nPlane` is the total number of planes imaged in each trial. For single-plane imaging, nPlane is 1. For multiplane imaging with setupA, this should be the same as the number of planes in fastZ configuration in ScanimageB.
