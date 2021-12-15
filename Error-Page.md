# Errors

MyFiles uses conventional HTTP response codes to indicate the success or failure of an API request.

In general: Codes in the 2xx range indicate success. Codes in the 4xx range indicate an error that failed given the information provided (e.g., a required parameter was omitted, a create resource failed, etc.). Codes in the 5xx range indicate an error with the server (these are rare).

## Errors occurring in the API was described in the next table.

| Error category | HTTP status | Error code | Error message |
| -------------- | ----------- | ---------- | ------------- |
| Entity error   | 409         | file_already_registered | The file you’re attempting to upload has already been uploaded. Update the request with an other file or change the filename of the file. |
| Invalid request error | 404| file_invalid_id | You are trying to find a file, with a file id invalid