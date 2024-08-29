# Setup

Once you have cloned the BrainViewer repository, navigate to the folder BrainViewer folder in an instance of MATLAB.
To run the application, right-click on BrainViewer.mlapp in the MATLAB directory and select 'Run' or type 'BrainViewer' into the command window.

The first time you run the application, a prompt will appeal on screen to request either downloading the iELVis repository or selecting a preexisting version of the repository on your computer. If choosing the download option, you will be asked where to store a copy of the repository. For both options, a text file titled 'iELVisPath.txt' will be generated within the 'utils' folder that will contain the full path to the repository. 

>[!TIP]
>The iELVis repository can be stored anywhere on your device. 
>My recommendation is either:
>1. The 'utils' folder
>2. A folder called 'Toolboxes' within your MATLAB documents folder

>[!IMPORTANT]
>Deleting the 'iELVisPath.txt' will cause this setup prompt to reappear the next time you open BrainViewer

# MATLAB Licenses and Toolboxes
The following MATLAB products/toolboxes are need to utilize all BrainViewer functionalities:
* MATLAB
* Image Processing Toolbox
* Statistics and Machine Learning Toolbox
* Curve Fitting Toolbox

### Next: [Recognized Folders and Data Structures](https://github.com/adkinson/BrainViewer/wiki/Data-and-Folder-Structures)