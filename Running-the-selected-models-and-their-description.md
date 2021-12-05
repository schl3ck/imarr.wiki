![Screenshot of the described page](https://github.com/schl3ck/imarr/raw/main/docs/modelRunner.png)

On this page all selected models are shown together with a progress bar and buttons to start or cancel the model, show the results of the model or configure options, if there are any.

## Lundquist Model

This model uses the reconstruction method initially developed by Lundquist (1950) and taken from [Vandas and Romashets (2017)](https://doi.org/10.1051/0004-6361/201731412). It uses the equations (1) through (3) as basis. More information can be found [here](https://unipub.uni-graz.at/obvugrhs/download/pdf/6713490?originalFilename=true) in Chapter 2.

## Gold-Hoyle Model

This model uses the reconstruction method initially developed by [Gold and Hoyle (1960)](https://doi.org/10.1093/mnras/120.2.89) and modified by [Vandas and Romashets (2017)](https://doi.org/10.1051/0004-6361/201731412). It uses the equations (28) through (30) as basis. More information can be found [here](https://unipub.uni-graz.at/obvugrhs/download/pdf/6713490?originalFilename=true) in Chapter 2.

## Export Data Model

This is actually not a reconstruction model but provided to export the data that was downloaded. It provides some options as described in the following:

![Export Data Options](https://github.com/schl3ck/imarr/raw/main/docs/exportModelOptions.png)

On the top you can choose which data to export. Available options are:

* all data
* selected data
* selected data plus additional data at the boundaries

The last options also needs a number specifying the number of data points that should be included additionally. This can be used for example to smooth the data with a running window without degrading the quality of the data points at the boundaries.  
To the right of these options are the data start and end times shown as well as the times of the selection boundaries and the interval of the data points.

Further below the variables to export can be selected and their names specified. Only the variables are available that were selected on the page [Selection of the datasets and their variables](https://github.com/schl3ck/imarr/wiki/Selection-of-the-datasets-and-their-variables).  
The magnetic field can be either exported as separate variables for each coordinate axis or as a single variable containing all coordinate axes (only works when exporting CDF files, see below).

At the bottom of the window the file format can be selected. Currently available are [CDF](https://cdf.gsfc.nasa.gov/) and Text (saved via [`numpy.savetxt`](https://numpy.org/doc/stable/reference/generated/numpy.savetxt.html)) formats.  
Both files can be compressed (generating a `.txt.gz` when using the text format) and a compression level (0-9) can be specified when using the CDF format.  
When using the text format, a custom delimiter can be specified. The default is a space.

Upon _starting_ the Export Data model, it will ask where the file should be saved.

## Dummy Model

This model is hidden in the application. It is included to outline and document the model API that is used by the application. If you want to create a new model or modify an existing one, you can refer to this model. All models live in their own folder in [`src/models`](https://github.com/schl3ck/imarr/tree/main/src/models).

----

Back to [Selection of the models to execute](https://github.com/schl3ck/imarr/wiki/Selection-of-the-models-to-execute)