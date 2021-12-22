# Errors

MyFiles uses conventional HTTP response codes to indicate the success or failure of an API request.

In general: Codes in the 2xx range indicate success. Codes in the 4xx range indicate an error that
failed given the information provided (e.g., a required parameter was omitted, a creation resource
failed, etc.). Codes in the 5xx range indicate an error with the server (these are rare).

## Errors occurring in the API was described in the next table.

| Error category        | HTTP status code | Error code              | Description                                                                                                                               |
|-----------------------|------------------|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| entity error          | 409              | file_already_registered | The file you’re attempting to upload has already been uploaded. Update the request with an other file or change the filename of the file. |
| invalid request error | 404              | file_id_invalid         | You try found a file, with invalid file id                                                                                                |
| invalid request error | 400              | file_invalid_extension  | You try upload a file with an invalid extension                                                                                           |
| api error             | 500              | webhook_error           | An error occurred with the execution of the webhook                                                                                       |

## Error Types

- **api error:** API errors cover other type of problem, and are extremely uncommon.
- **entity error:** These errors occurs when something it was wrong to try modified the entities.
- **invalid request error:** Invalid request errors arise when your request has invalid parameters.

## Error Codes

- **file_already_registered:** you try to upload a file already registered
- **file_id_invalid:** The id isn't assigned to any resource.
- **file_invalid_extension:** The extension of the file is different to CSV, remember only can save
  files with extension CSV.
- **webhook_error:** An error occurred with the webhook (e.g, connection refused, temporally
  problem)

## HTTP Status Code Summary
