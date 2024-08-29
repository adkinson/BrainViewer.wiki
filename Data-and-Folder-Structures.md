The BrainViewer application is based on data and folder structures built using Freesurfer in conjunction with image postprocessing steps commonly performed for post-op reconstruction of sEEG electrode implantations. These reconstructions are performed by research labs at the Baylor College of Medicine Department of Neurosurgery.

# Folder Structures
## Single Subject
Let's say we've gone through imaging processing on FreeSurfer for a subject named 'ABC'. By the end, we want to have a folder directory that looks similar to the following:
> - ABCDatafile
>   - IMG
>     - ABC
>       - label
>       - mri
>       - scripts
>       - stats
>       - surf
>       - tmp
>       - touch
>       - trash

>[!IMPORTANT]
>Note that the subject name (ABC) is identified in two locations in the folder tree:
>1. At the top level in the ABCDatafile folder
>2. At the third level within the IMG folder

When using the Load>Patient(s) option, you'll want to select the 'ABCDatafile' folder. The application will then read through the tree structure and offer the user a set of defined options that can be loaded into the viewing pane.

## Multiple Subjects
When using Load>Patient(s), selecting multiple 'ABCDatafiles' is permitted (granted they are within the same folder). When multiple subjects are selected, the application will attempt to find a folder labeled 'fsaverage' that could be located within the IMG folder of one of the selected subjects. If no 'fsaverage' folder is detected, you will be prompted to select the 'fsaverage' folder manually. The creation of the 'fsaverage' folder is an optional processing step when using Freesurfer for brain surface reconstructions. See the [Freesurfer Wiki][freesurferWiki] for more details.

## Next: [Using BrainViewer][useGUILink]

[freesurferWiki]: https://surfer.nmr.mgh.harvard.edu/fswiki

[useGUILink]: https://github.com/adkinson/BrainViewer/wiki/Using-BrainViewer