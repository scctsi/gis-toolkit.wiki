# Overview
The input folder has a sample of the two different input files that the Python program can accept:
* **A file with street addresses - addresses.xlsx**: The 4 required columns are street, city, state, and 5 digit ZIP code (the columns must be labeled exactly as in the sample file). 
* **A file with a Geocoded FIPS identifier - geocoded.xlsx**: The required column is SPATIAL_GEOID and consists of a code that is the "state FIPS" + "county FIPS" + "census tract" concatenated together. Please ensure that this column is set to a String format so that Excel does not drop the leading zero(s). 

NOTE: The python program currently supports .csv, .xls and .xlsx files.

Run the following command:
```
python main.py
```

A file named 'geocoded.xlsx' will be placed in the output directory after the program has finished geocoding (if applicable) and applying SEDoH enhancements to the input file.