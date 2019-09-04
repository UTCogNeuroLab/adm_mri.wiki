## Overview
Actigraphy data is collected using Philips Respironics Actiwatch 2.0 (Bend, OR, USA) and sleep-wake scoring is carried out using Actiware 6.0. Data is collected continuously in zero-crossings mode for 10-14 days using 30 second epochs. <br>

1. Exporting Actiware files
2. Processing
3. Calculating circadian measures

### Exporting Actiware files
Set Export settings through **Tools > Options > Export**. Make sure the following boxes are checked: <br>
* 'Interval Type' Column
* Database Friendly Column Names
* Epoch-by-Epoch List

Export data by using **Tools > Batch Export** <br>

When exporting, make sure duplicate subject data files are not selected.

### Processing

Move data exported from redcap into a folder labeled “old” within `C:\Users\memlab\Desktop\actigraphData_Aging`
 
Download most recent sleep survey data to a raw csv from RedCap to `C:\Users\memlab\Desktop\actigraphData_Aging`. Must contain columns labelled ‘record_id’ and ‘actigraph_off’.

Run the python script “actigraph2.py” within `C:\Users\memlab\Desktop\actigraphData_Aging` 
Open command prompt and type: <br><br>
`cd Desktop\actigraphData_Aging` <br>
`python actigraph2.py` <br><br>
Cleaned files will be output to folder labeled “new” 

### Calculating circadian measures

Run **CAR_measures.Rmd** script <br>

For a description of these measures, see the [circadian measures](https://github.com/UTCogNeuroLab/AgingStudy/wiki/Circadian-measures) page. <br>