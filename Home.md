
# Welcome to the RestAPI wiki!
Please remember that this RestAPI still is under development, therefore some documentation and functions are missing or deprecated.

**TOC**
- [Service](#service)
- [Wiki](#wiki)
- [Blog](#blog)
- [Calendar](#calendar)

## Services
### GET
#### `GET` ```/api/services/```
Retrieve a list of all services.

| Parameter  |                 Description                     |
|------------|-------------------------------------------------|
| page       | A page number within the paginated result set.  |

**Response Format:**
````JSON
{
    "count": 2,
    "services": [
        {
            "name": "Marvel Wiki",
            "userId": 1,
            "_id": "5e2c6d3b9c2eec715c064d8b",
            "type": "wiki",
            "request": {
                "type": "GET",
                "url": "http://localhost/services/5e2c6d3b9c2eec715c064d8b"
            }
        },
        {
            "name": "Test",
            "userId": 1,
            "_id": "5e2c8b0db8871cb2602f482d",
            "type": "blogg",
            "request": {
                "type": "GET",
                "url": "http://localhost/services/5e2c8b0db8871cb2602f482d"
            }
        }
    ]
}
````


#### `GET` ```/api/services/{serviceId}/```
View details of a given serviceId.

| Parameter  |                      Description                     |
|------------|------------------------------------------------------|
| serviceId  | The given id of the service.                         |

**Response Format:**

````JSON
{
    "service": {
        "_id": "5e2c8b2783f7972b7075c63d",
        "name": "Test2",
        "type": "blogg",
        "userId": 1
    },
    "request": {
        "type": "GET",
        "description": "Get all services",
        "url": "http://localhost/services"
    }
}
````


### POST
#### `POST` ```/api/services/```
Create a service by providing the parameters bellow.

| Parameter  |                      Description                     |
|------------|------------------------------------------------------|
| name       | The given name of the service.                       |
| type       | Service-specific type, _wiki_, _blogg_, _calender_.  |
| userId     | The administrator userId.                            |

**Response Format:**
````JSON
Not implemented yet.
````

### PATCH
#### `PATCH` ```/api/services/{serviceId}/```
Update service details by providing the parameters bellow.

| Parameter  |                      Description                     |
|------------|------------------------------------------------------|
| name       | The given name of the service.                       |
| type       | Service-specific type, _wiki_, _blogg_, _calender_.  |
| userId     | The administrator userId.                            |

**Response Format:**
````JSON
Not implemented yet.
````

### DELETE
#### `DELETE` ```/api/services/{serviceId}/```
Delete a service by providing the parameters bellow.

| Parameter  |                      Description                     |
|------------|------------------------------------------------------|
| serviceId  | The given id of the service.                         |

**Response Format:**
````JSON
Not implemented yet.
````

## Wiki
### GET
**Not implemented yet.**

### POST
#### `POST` ```/api/wikis/article/```
Create an article by providing the parameters bellow.

| Parameter  |                      Description                     |
|------------|------------------------------------------------------|
| wikiId  | The given id of the wiki.                         |
| createdUserId| The given id of the user who creates the article|
| acceptedUserId| The given id of the user who accepts the article|
| title| The title of the article|
| date | The date when the article is created|
| hidden| Hides the article from the public (default: **false**)|
| locked| Locks the article from editing (default: **false**)|
| source| The source of the articles contents|

### PATCH
**Not implemented yet.**

### DELETE
**Not implemented yet.**

## Blog
### GET
**Not implemented yet.**

### POST
**Not implemented yet.**

### PATCH
**Not implemented yet.**

### DELETE
**Not implemented yet.**

## Calendar
### GET
**Not implemented yet.**

### POST
**Not implemented yet.**

### PATCH
**Not implemented yet.**

### DELETE
**Not implemented yet.**
