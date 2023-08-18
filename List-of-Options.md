<br><p align="center">These are all the options that can be used to adjust the output</p><br>

### `-scan`: scans _all_ files within the specified folder and returns result of all data.
### `-deepscan`: scan _all_ files within the filesystem starting at the specified folder and returns result of all data.
### `-f`: allows you to use regex to filter results.
### `-l`: labels results and organizes them by file.
### `-rd`: removes all duplicates from extraction and only retrieves one copy of each.
### `-fd`: find all duplicates and retrieves a list of each one.
### `-ex <folder1> <folder2> ..`: excludes folders from `-deepscan`. 

<br><hr><br>

<p align="center">Only one of these options will be considered when being used, based on hard coded precedent</p><br>

### `-txt`: returns results as a text file.
### `-cli`: outputs results through the terminal.
### `-csv`: outputs results as comma-separated values.
### `-tsv`: outputs results as tab-separated values.
### `-excel`/`-xlsx`: outputs results as an Excel spreadsheet file.