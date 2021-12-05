In this Wiki you find a short description of each page of the program as well as some information about the model API.

1. [Selection of the observatory, date and time](https://github.com/schl3ck/imarr/wiki/Selection-of-the-observatory,-date-and-time)
1. [Selection of the datasets and their variables](https://github.com/schl3ck/imarr/wiki/Selection-of-the-datasets-and-their-variables)
1. [Precise selection of the start and end of the flux rope](https://github.com/schl3ck/imarr/wiki/Precise-selection-of-the-start-and-end-of-the-flux-rope)
1. [Selection of the models to execute](https://github.com/schl3ck/imarr/wiki/Selection-of-the-models-to-execute)
1. [Running the selected models and their description](https://github.com/schl3ck/imarr/wiki/Running-the-selected-models-and-their-description)

### Menu Bar

The program uses sessions to store the entered information in memory and can also be saved to disk and loaded again. This is done via the menu bar at the top. Another entry in the menu bar can be used to navigate between the pages. Not all pages might be available depending on the information stored in the session.

### Adding new models to the application

The models use an API that enables the application to be extended with new reconstruction models without the need to modify any application specific files. The included [Dummy Model](https://github.com/schl3ck/imarr/wiki/Running-the-selected-models-and-their-description#dummy-model) outlines this API.