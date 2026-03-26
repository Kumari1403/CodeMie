The system fails to read and validate all records from input files.
This occurs when processing CSV files containing special characters, leading spaces, or empty fields.
As a result, record counts do not match with expected data sources such as Avro files.
The expected behavior is that all records should be read and validated accurately regardless of formatting issues.
