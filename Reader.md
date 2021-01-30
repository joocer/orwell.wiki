
Create a data reader

### PARAMETERS

- **select**   -  list of strings (optional)  
A list of the names of the columns to return from the dataset,
the default is all columns
- **from_path**   -  string  
The path to the data

- **where**   -  callable (optional)  
A method (function or lambda expression) to filter the returned
records, where the function returns True the record isreturned, False the record is skipped. The default is allrecords
- **inner_reader**   -  BaseReader (optional)  
The reader class to perform the data access tasks, the default
is GoogleCloudStorageReader
- **data_format**   -  string (optional)  
Controls how the data is interpretted. 'json' will parse to a
dictionary before 'select' or 'where', 'text' will just returnthe line that has been read, the default is 'json'
- **date_range**   -  tuple of datetimes (optional)  
The dates to search for data between, the first value is the
start date, the second is the end date, default for both istoday
- **start_date**   -  datetime (optional)  
The starting date of the range to read over - if used with
'date_range', this value will be preferred, default is today
- **end_date**   -  datetime (optional)  
The end date of the range to read over - if used with
'date_range', this value will be preferred, default is today
- **extension**   -  string (optional)  
The extention of the partitions being read, defaults to .jsonl
Note, .lzma is automatically handled
- **thread_count**   -  integer (optional)  
Use multiple threads to read data files, the default is to not
use additional threads, the maximum number of threads is 8
- **fork_processes**   -  boolean (experimental)  
Create parallel processes to read data files

- **step_back_days**   -  integer (experimental)  
DO NOT USE: placeholder for future functionality

### NOTE

- **Different inner_readers may take or require additional parameters.**  
### YIELDS

- **dictionary (string if data format is 'text')**  
### RAISES

- **TypeError**   -   
Reader 'select' parameter must be a list

- **TypeError**  
Reader 'where' parameter must be Callable or None

- **TypeError**  
Data format unsupported

- **InvalidCombinationError**  
Forking and Threading can not be used at the same time

