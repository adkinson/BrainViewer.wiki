The BrainViewer application is based on data and folder structures built using Freesurfer in conjunction with image postprocessing steps commonly performed for post-op reconstruction of sEEG electrode implantations. These reconstructions are performed by research labs at the Baylor College of Medicine Department of Neurosurgery.

# Subject Folder Structure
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