![Screenshot of the described page](https://github.com/schl3ck/imarr/raw/main/docs/plotSelection.png)

On the left all downloaded data is plotted. The variables that correspond to the same dataset are grouped together and the dataset name is written above that group. The time axis of all sub-plots are synced. Above the plot some buttons are provided by matplotlib to interact with the plot. From left to right they perform

* Reset the view to the initial one
* Undo the last action
* Redo
* Pan
* Zoom (hold the `X` or `Y` key to constrain the action to that axis)
* Configure some options of the plot. Expect the plot to be not readable anymore after modification since the provided options do not overlap with the more complex layout that is used in the plot
* Save the plot

To the right of the plot some information will be displayed upon interacting with the plot. This information includes the selected start and end time and the data values currently under the mouse cursor. Also a checkbox labelled _Lock selection_ is available. This checkbox should be checked, when the plot is saved to include the boundary selection in the saved image. When it is checked, no change can be made to the selection though (this is because different drawing methods are used depending on the checkbox state).

Upon hovering with the mouse cursor over the plot a vertical, red dashed line is shown under the cursor to aid in the selection process. The boundaries are marked with vertical blue lines. To select the start and end times of the flux rope, simply click respectively with your left and right mouse button into the plot. The program automatically swaps the start and end position if they are in the wrong order (start time after end time). You can use the zoom feature from matplotlib to select the boundaries very precise. If you happen to click with the wrong mouse button, you can use the _Undo_ and _Redo_ button placed to the right of the plot, or press `Ctrl+Z` and `Ctrl+Y` respectively.

If you have enabled either the zoom or pan mode in the matplotlib toolbar, then the selection is disabled to prevent picking up the wrong positions.

-----

Back to [Selection of the datasets and their variables](https://github.com/schl3ck/imarr/wiki/Selection-of-the-datasets-and-their-variables)  
Continue to [Selection of the models to execute](https://github.com/schl3ck/imarr/wiki/Selection-of-the-models-to-execute)