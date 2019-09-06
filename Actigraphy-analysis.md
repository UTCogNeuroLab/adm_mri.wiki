## Overview
Actigraphy data is collected using Philips Respironics Actiwatch 2.0 (Bend, OR, USA) and sleep-wake scoring is carried out using Actiware 6.0. Data is collected continuously in zero-crossings mode for 10-14 days using 30 second epochs. <br>

1. Exporting Actiware files
2. Processing
3. Calculating circadian measures

### Exporting Actiware files
Check the Export settings through **Tools > Options > Export**. Make sure the following boxes are checked: <br>
* 'Interval Type' Column
* Database Friendly Column Names
* Epoch-by-Epoch List <br>

Click **Ok** <br>

Then, go to **Tools > Text File Export Batch** <br>
* Click **Next**
* Click **Individual Export Text Files (.csv or .txt)** and set **Destination Folder** to `C:\Users\Memlab-admin\Actigraphy\old`, then click **Next**
* Click **Select All** and then *deselect* duplicates and subjects without 'New Analysis', then click **Next**
* Click **Finish**

### Processing
Make sure the Box Desktop app is running and that you are using a Mac computer. <br>

Move data exported from redcap into the `/Box/UTCogNeuro/Aging Decision Making R01/Data/Actigraphy/raw` folder. <br>

Run **actigraphy3.py** script <br>

Processed actigraphy files will be in `/Box/UTCogNeuro/Aging Decision Making R01/Data/Actigraphy/processed`.

### Calculating circadian measures

Run **CAR_measures.Rmd** script <br>

For a description of these measures, see the [circadian measures](https://github.com/UTCogNeuroLab/AgingStudy/wiki/Circadian-measures) page. <br>