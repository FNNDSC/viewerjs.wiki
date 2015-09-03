# Welcome to the viewerjs wiki!

Here we explain how to interact with the embedded neuroimage visualization object (VObj) through peripheral device controls and the interactive user interface.

Currently the VObj's GUI is comprised of a toolbar with action buttons, a central neuroimage visualization square and a thumbnails bar with an automatically generated snapshot image of the middle slice for each 3D neuroimage volume. The visualization square provides cross-sectional slice rendering of the 3D datasets. Up to four thumbnail images can be dragged and dropped from the thumbnail bar into the visualization square for simultaneous visualization of their corresponding volumes. Only those volumes being visualized in the visualization square are kept in memory to diminishing the possibility of out-of-memory crashes. Therefore every time a thumbnail is dropped into the visualization square a new local or remote data loading is triggered. Finally a volume can then be unloaded from the visualization square by dragging and dropping it back into the thumbnails bar. 

![alt_tag](https://raw.githubusercontent.com/FNNDSC/viewerjs/master/doc/images/viewer1.jpg)