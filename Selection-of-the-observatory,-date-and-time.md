![Screenshot of the described page](https://github.com/schl3ck/imarr/raw/main/docs/observatorySelection.png)

### Observatory groups

On the first page you can select the observatory group in the left-most list. These are taken directly from [NASA's CDA system](https://cdaweb.gsfc.nasa.gov/index.html/) (coordinated data analysis system). Select a group by clicking on it.

Upon selecting a group the list in the center is populated with the observatories that are included in the group. You have to select an observatory from this list to continue to the next page.

Below the observatory group list is a button _Reload_ to reload the list of observatory groups from CDAS, otherwise they will be loaded from cache all the time.

### Date and time

This date and time selection is for the data download. The precise boundaries of the flux rope are selected in [Precise selection of the start and end of the flux rope]().

On the right side of the page are three textboxes located. The start date, duration and end date can be entered there, but only two of them are needed and the third is calculated based on the entered information. By default the start date and duration are enabled and the end date will be calculated. Use the checkboxes that are located directly above the textboxes to enable and disable the corresponding textbox.

The accepted format for the start and end date is RFC 3339, specifically `YYYY-MM-DD[ hh[:mm[:ss]]]` where `YYYY` is the year, `MM` the month, `DD` the day, `hh` the hour in 24-hours format, `mm` the minutes and `ss` the seconds. The hours, minutes and seconds are optionally (denoted by `[]`). Instead of the `:` separating the time components also `.`, `-` and a space are accepted. Another format that is accepted is the Julian Day, but not the modified Julian Day.

The accepted format for the duration input is `<number><unit>` where `<number>` is any positive integer and `<unit>` is one of `d` (days), `h` (hours), `m` (minutes) and `s` (seconds). Multiple combinations of them can be specified (e.g. `2d 12h`).

-----

Continue to [Selection of the datasets and their variables](https://github.com/schl3ck/imarr/wiki/Selection-of-the-datasets-and-their-variables)