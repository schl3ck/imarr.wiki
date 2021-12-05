![Screenshot of the described page](https://github.com/schl3ck/imarr/raw/main/docs/datasetSelection.png)

## Datasets

In the list at the top left all datasets are shown that contain data in the whole time range that was selected on the previous page ([Selection of the observatory, date and time](https://github.com/schl3ck/imarr/wiki/Selection-of-the-observatory,-date-and-time)). When clicking on a dataset, its detailed information is displayed to the right of the list. This information also includes a link to notes about the dataset. There the variables are described that are included in the dataset.

Select a dataset by clicking on it and then on the button _Select Dataset_ or by clicking into the black checkbox in front of the dataset name in the dataset list.

After selecting the datasets, click on _Get Variables_ to download the associated variables and populate the variable lists below the button.

## Variables

Below the button _Get Variables_ are the variable lists that are populated with said button. You have to select the correct variable in the corresponding list to let the program know, which variable contains which data (e.g. select the magnetic field data in the _Magnetic Field_ list, the plasma-&beta; in the _Plasma Beta_ list and so on). You can select or deselect a dataset variable by clicking on it. The _Magnetic Field_ list allows multiple variables to be selected, whereas all other lists don't allow this. A dataset variable can only be selected in one list at the same time.

When you have selected all dataset variables that you need, then click on _Continue_. A window will open that asks you, in which data format the magnetic field is stored in.

![Magnetic field format selection](https://github.com/schl3ck/imarr/raw/main/docs/magDirSelection.png)

Depending on the dataset variables you have to choose either a coordinate system direction or `vector` or `total`. Here the notes from the dataset can come in handy too, as they may specify if each selected dataset variable contains only a single coordinate axis value (e.g. one variable contains the X-axis, another variable the Y-axis and a third variable the Z-axis) or a single dataset variable contains all three coordinates. Select `x`, `y` or `z` in the former case and `vector` in the latter case. `total` should be selected for a dataset variable that contains the absolute value of the magnetic field. The application takes an initial guess by testing the dataset variable names against multiple regular expressions.

-----

Back to [Selection of the observatory, date and time](https://github.com/schl3ck/imarr/wiki/Selection-of-the-observatory,-date-and-time)  
Continue to [Precise selection of the start and end of the flux rope](https://github.com/schl3ck/imarr/wiki/Precise-selection-of-the-start-and-end-of-the-flux-rope)