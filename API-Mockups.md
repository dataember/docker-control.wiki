# Temporary API mockups

# /endpoint

## GET
---
Retrieve the list of all docker daemons known.

### Headers
* content-type:application/json

### Response

**Example**
```json
[
    {
        "hostname":"hostname",
        "port": 2375
    }
]
```

## Post
---
Add or update an existing Endpoint.

### Request
Update or create an Endpoint.

### Headers
* content-type:application/json

**Example**
```json
{
    "hostname":"docker01",
    "port": 2375
}
```

### Response
#### Headers
* 201 Created - If new Endpoint is created
* 304 (Not Modified) - If Endpoint already exists
* Location: /endpoint/123