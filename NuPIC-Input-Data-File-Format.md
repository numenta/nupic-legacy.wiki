[Running swarms](Running-Swarms) and using the [OPF Run Experiment](Running-Swarms#running-models-discovered-by-the-swarm) interface requires your input data to be in a certain format, described in this document.

### Header Rows

The first 3 lines of each input CSV file are special header rows. The first line contains the field names, the second line contains the field types, and the 3rd line contains special flags for each column. 

#### Row 1: Field Names

The first row consists of the names of the fields, which are used to identify input columns within swarm descriptions and model parameters. These field names are tied directly to encoders defined within model parameters. 

#### Row 2: Field Types

- `datetime`
  
    Valid date format strings are:
    - `%Y-%m-%d %H:%M:%S.%f`
    - `%Y-%m-%d %H:%M:%S:%f`
    - `%Y-%m-%d %H:%M:%S`
    - `%Y-%m-%d %H:%M`
    - `%Y-%m-%d`
    - `%m/%d/%Y %H:%M`
    - `%m/%d/%y %H:%M`
    - `%Y-%m-%dT%H:%M:%S.%fZ`
    - `%Y-%m-%dT%H:%M:%SZ`
    - `%Y-%m-%dT%H:%M:%S`
- `integer`
- `float`
- `boolean`
- `list`
  
    > TODO: Need details about `list`.

#### Row 3: Flags

The allowed special flags are reset (R), sequence (S), timestamp (T), and category (C). TODO: Include more details.

- `R`: reset - Specify that a reset should be inserted into the model when this field evaluates to true. This is used to manually insert resets.
- `S`: sequence - Specify that a reset should be inserted into the model when this field changes. This is used when you have a field that identifies sequences and you want to insert resets between each sequence.
- `T`: timestamp - This identifies a date/time field that should be used as the timestamp for aggregation and other time-related functions.
- `C`: category - This indicates that the category encoder should be used.

### Rows 4 - ∞: Data

The remaining rows are assumed to be data rows that match the headers above. 

### Example

Here is an extract of the first few lines from the hotgym.csv file:

    gym,address,timestamp,consumption
    string,string,datetime,float
    S,,T,
    Balgowlah Platinum,Shop 67 197-215 Condamine Street Balgowlah 2093,2010-07-02 00:00:00.0,5.3
    Balgowlah Platinum,Shop 67 197-215 Condamine Street Balgowlah 2093,2010-07-02 00:15:00.0,5.5
