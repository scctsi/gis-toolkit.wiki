# Overview
The input folder has a sample of the two different input files that the Python program can accept based on whether addresses have been geocoded:
* **A file with street addresses - addresses.xlsx**: The 4 required columns are street, city, state, and 5 digit ZIP code (the columns must be labeled exactly as in the sample file). 
* **A file with a Geocoded FIPS identifier - geocoded.xlsx**: The required column is SPATIAL_GEOID and consists of a code that is the "state FIPS" + "county FIPS" + "census tract" concatenated together. Please ensure that this column is set to a String format so that Excel does not drop the leading zero(s). 

Additionally input files may require columns based on the version of enhancement: with the **latest data**, or **comprehensively** (with time of each data's collection respective to each address's date range(s)).

When enhancing comprehensively, the required columns are address_start_date and address_end_date for each address with the format 'yyyy-mm-dd' (the start date must be before the end date).

NOTE: The python program currently supports .csv, .xls and .xlsx files.

A file named 'enhanced.xlsx' will be placed in the output directory after the program has finished geocoding (if applicable) and applying SEDoH enhancements to the input file.

# Enhancement
On a Windows machine, the enhance.exe executable can be run from the command line:
```
enhance.exe
```
On other operating systems you may run the following command:
```
python main.py
```

Both commands can include the following parameters:
* **-f file**: Name of file to enhance, must be in input folder. Default is 'addresses.xslx'
* **-g geocode**: If input does not include Geocoded FIPS identifier, you must opt into geocoding. Default is None. Options are None and 'geocode'.
* **-v version**: Whether enhancing with latest data or comprehensively. Default is 'latest'. Options are 'latest and 'comprehensive'.

Sample 1: Command for enhancing with geocoding and latest data:
```
enhance.exe -f my_input_file.csv -g geocode
```

Sample 2: Command for enhancing without geocoding and comprehensive enhancement:
```
enhance.exe -f my_input_file.csv -v comprehensive
```

Sample 3: Command for enhancing with geocoding and comprehensive enhancement:
```
enhance.exe -f my_input_file.csv -g geocode -v comprehensive
```