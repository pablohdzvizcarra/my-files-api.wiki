# WebHook Specification

This API contains a basic Hook that is triggered when occurs events are related to the files.

Events

| Event           | Payload         |
|-----------------|-----------------|
| file_added      | $event.add      |
| file_changed    | $event.change   |
| file_removed    | $event.remove   |
| file_downloaded | $event.download |

### event.add

```json
{
  "id": "file id",
  "resourceType": "file",
  "eventType": "FILE_ADDED",
  "name": "name of the file with extension example: example.csv",
  "dateAdded": "Time format in ISO 8601",
  "uri": "this URI represents the resource in the API",
  "notes": [
    "note one",
    "note two"
  ]
}

```

### event.change

```json
{
  "id": "file id",
  "resourceType": "file",
  "eventType": "FILE_UPDATE",
  "name": "name of the file with extension example: example.csv",
  "dateAdded": "Time format in ISO 8601",
  "uri": "this URI represents the resource in the API",
  "notes": [
    "note one",
    "note two"
  ]
}

```

### event.remove

```json
{
  "id": "file id",
  "resourceType": "file",
  "eventType": "FILE_REMOVE",
  "name": "name of the file with extension example: example.csv",
  "dateAdded": "Time format in ISO 8601",
  "uri": "this URI represents the resource in the API",
  "notes": [
    "note one",
    "note two"
  ]
}

```

### event.download

```json
{
  "id": "file id",
  "resourceType": "file",
  "eventType": "FILE_DOWNLOAD",
  "name": "name of the file with extension example: example.csv",
  "dateAdded": "Time format in ISO 8601",
  "uri": "this URI represents the resource in the API",
  "notes": [
    "note one",
    "note two"
  ]
}

```