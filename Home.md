# Welcome to the viewerjs wiki!

Here we explain how to interact with the embedded neuroimage visualization object (VObj) through peripheral device controls and the interactive user interface.

Currently the VObj's GUI is comprised of a toolbar with action buttons, a central neuroimage visualization square and a thumbnails bar with an automatically generated snapshot image of the middle slice for each 3D neuroimage volume. The visualization square provides cross-sectional slice rendering of the 3D datasets. Up to four thumbnail images can be dragged and dropped from the thumbnail bar into the visualization square for simultaneous visualization of their corresponding volumes. Only those volumes being visualized in the visualization square are kept in memory to diminishing the possibility of out-of-memory crashes. Therefore every time a thumbnail is dropped into the visualization square a new local or remote data loading is triggered. Finally a volume can then be unloaded from the visualization square by dragging and dropping it back into the thumbnails bar. 

![alt_tag](https://raw.githubusercontent.com/FNNDSC/viewerjs/master/doc/images/viewer1.jpg)

User interactive actions can be independently generated on each 3D neuroimage volume in the visualization square. Here is the correspondence between the possible interactive actions and peripheral device controls:
* **Cross-sectional slice navigation:** With the focus on a specific volume then roll the mouse wheel.
* **Pointing at a specific image location:** With the mouse over a specific volume press the SHIFT key and then move the mouse to the desired location. The depicted blue pointer will also show up in the collaborator's visualization during a realtime collaboration session. The blue pointer disappears when the user navigates to a different image slice. 
* **Vertical image flipping:** With the focus on a specific volume press the Q key. Alternatively press the CTRL key and drag the mouse in the vertical direction.
* **Horizontal image flipping:** With the mouse over a specific volume press the W key. Alternatively press the CTRL key and drag the mouse in the horizontal direction.
* **Window leveling:** With the mouse over a specific volume and the left mouse button pressed slowly move the mouse a short distance. **Note: moving the mouse faster or a longer distance will then trigger the dragging of the volume towards the thumbnails bar.** 
* **Image panning:** With the mouse wheel pressed over a specific volume move the mouse in any direction.
* **Image zooming:** With the right mouse button pressed over a specific volume move the mouse in the vertical direction.