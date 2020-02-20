
# Welcome to the RestAPI wiki!
Please remember that this RestAPI still is under development, therefore some documentation and functions are missing or deprecated.

**TOC**

- [Service](#service)
- [Wiki](#wiki)
- [Blog](#blog)
- [Calendar](#calendar)

## Services
### GET
#### `GET` ```/v1/services/```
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


#### `GET` ```/v1/services/{serviceId}/```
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
#### `POST` ```/v1/services/```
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
#### `PATCH` ```/v1/services/{serviceId}/```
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
#### `DELETE` ```/v1/services/{serviceId}/```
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
#### `GET` ```/v1/wiki/```

Retrieves all current wikis. 

**Response Format:**

````JSON
{
    "count": 2,
    "wiki": [
        {
            "_id": "5e2ccd806a5b16f340992d7b",
            "private": false,
            "request": {
                "type": "GET",
                "url": "http://localhost:8080/wiki/5e2ccd806a5b16f340992d7b"
            }
        },
        {
            "_id": "5e3d8eb1a235eb3c059132d2",
            "private": false,
            "request": {
                "type": "GET",
                "url": "http://localhost:8080/wiki/5e3d8eb1a235eb3c059132d2"
            }
        }
    ]
}
````



#### `GET` ```/v1/wiki/{wikiId}```

Retrieves information about one wiki.

| Parameter | Description               |
| --------- | ------------------------- |
| wikiId    | The given Id of the wiki. |

**Response format:**

```json
{
    "wiki": {
        "private": false,
        "_id": "5e2ccd806a5b16f340992d7b",
        "service": "5e2c6d3b9c2eec715c064d8b",
        "__v": 0
    },
    "request": {
        "type": "GET",
        "url": "http://localhost:8080/wiki"
    }
}
```



#### `GET` ```/v1/wiki/articles/{wikiId}```

Retrieves all articles of one wiki.

| Parameter | Description              |
| --------- | ------------------------ |
| wikiId    | The given Id of the Wiki |

**Response format:**

```json
{
    "count": 2,
    "articles": [
        {
            "_id": "5e4bf129a2138b1d859afc85",
            "created_user_id": "5e4bd5f0f6a2f81a32fbcf8d",
            "accepted_user_id": "5e4bd5f0f6a2f81a32fbcf8d",
            "title": "Test",
            "date": "2020-02-18T00:00:00.000Z",
            "hidden": false,
            "request": {
                "type": "GET",
                "url": "http://localhost:8080/article/5e4bf129a2138b1d859afc85"
            }
        },
        {
            "_id": "5e4cf385ae90bf2c0e942288",
            "created_user_id": "5e4bd5f0f6a2f81a32fbcf8d",
            "accepted_user_id": "5e4bd5f0f6a2f81a32fbcf8d",
            "title": "Marvel",
            "date": "2020-02-19T00:00:00.000Z",
            "hidden": false,
            "request": {
                "type": "GET",
                "url": "http://localhost:8080/article/5e4cf385ae90bf2c0e942288"
            }
        }
    ]
}
```



#### `GET` ```/v1/wiki/article/{articleId}```

Retrieves information about the given articleId.

| Parameter | Description                 |
| --------- | --------------------------- |
| articleId | The given Id of the article |

**Response format:**

```json
{
    "article": [
        {
            "_id": "5e4bf129a2138b1d859afc85",
            "created_user_id": "5e4bd5f0f6a2f81a32fbcf8d",
            "accepted_user_id": "5e4bd5f0f6a2f81a32fbcf8d",
            "title": "Test",
            "date": "2020-02-18T00:00:00.000Z",
            "hidden": false,
            "locked": false,
            "source": "Hej, jag gillar glass.",
            "request": {
                "message": "Retrive all articles from one wiki",
                "type": "GET",
                "url": "http://localhost:8080/articles/5e2ccd806a5b16f340992d7b"
            }
        }
    ]
}
```



#### `GET` ```/v1/wiki/article/{articleId}/history```

Retrieves history information about the given articleId.

| Parameter | Description                 |
| --------- | --------------------------- |
| articleId | The given Id of the article |

**Response format:**

```json
{
  "count": 3,
  "history": [
    {
      "_id": "5e4e40f862ae2e1ed62cc919",
      "article_id": "5e4bf129a2138b1d859afc85",
      "created_user_id": "5e4bd5f0f6a2f81a32fbcf8d",
      "title": "Test",
      "date": "2020-02-19T23:00:00.000Z",
      "request": {
        "type": "GET",
        "url": "http://localhost:8080/v1/wiki/article/history/5e4e40f862ae2e1ed62cc919"
      }
    },
    {
      "_id": "5e4e417cfe3d201f44e8dd41",
      "article_id": "5e4bf129a2138b1d859afc85",
      "created_user_id": "5e4bd5f0f6a2f81a32fbcf8d",
      "title": "Test",
      "date": "2020-02-19T23:00:00.000Z",
      "request": {
        "type": "GET",
        "url": "http://localhost:8080/v1/wiki/article/history/5e4e417cfe3d201f44e8dd41"
      }
    },
    {
      "_id": "5e4e49849959e32449391f58",
      "article_id": "5e4bf129a2138b1d859afc85",
      "created_user_id": "5e4bd5f0f6a2f81a32fbcf8d",
      "title": "Test",
      "date": "2020-02-19T23:00:00.000Z",
      "request": {
        "type": "GET",
        "url": "http://localhost:8080/v1/wiki/article/history/5e4e49849959e32449391f58"
      }
    }
  ]
}
```



#### `GET` ```/v1/wiki/article/history/{historyId}```

Retrieves  information about the given historyId.

| Parameter | Description                      |
| --------- | -------------------------------- |
| historyId | The given Id of the history item |

**Response format:**

```json
{
  "history": [
    {
      "_id": "5e4e40f862ae2e1ed62cc919",
      "article_id": "5e4bf129a2138b1d859afc85",
      "created_user_id": "5e4bd5f0f6a2f81a32fbcf8d",
      "title": "Test",
      "date": "2020-02-19T23:00:00.000Z",
      "source": "Lorem,ipsum",
      "request": {
        "type": "GET",
        "url": "http://localhost:8080/v1/wiki/article/5e4bf129a2138b1d859afc85/history/"
      }
    }
  ]
}
```



### POST
#### `POST` ```/v1/wiki/article/```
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
| tags | Specific tags for the article (required: **false**) |
| source| The source of the articles contents|

#### `POST` ```/v1/wiki/article/history```

Create an article history item by providing the parameters bellow.

| Parameter     | Description                                      |
| ------------- | ------------------------------------------------ |
| articleId     | The given id of the article                      |
| createdUserId | The given id of the user who creates the article |
| title         | The title of the article                         |
| date          | The date when the article is created             |
| source        | The source of the articles contents              |



### PATCH

#### `PATCH` ```/v1/wiki/article/{articleId}```

Update the article by providing the parameters bellow in a JSON body.

| Parameter      | Description                                            |
| -------------- | ------------------------------------------------------ |
| wikiId         | The given id of the wiki.                              |
| createdUserId  | The given id of the user who creates the article       |
| acceptedUserId | The given id of the user who accepts the article       |
| title          | The title of the article                               |
| date           | The date when the article is created                   |
| hidden         | Hides the article from the public (default: **false**) |
| locked         | Locks the article from editing (default: **false**)    |
| tags           | Specific tags for the article (required: **false**)    |
| source         | The source of the articles contents                    |

### DELETE

#### `DELETE` ```/v1/wiki/article/{articleId}```

Delete an article by providing the parameters bellow.

| Parameter | Description                 |
| --------- | --------------------------- |
| articleId | The given Id of the article |

#### `DELETE` ```/v1/wiki/article/history/{historyId}```

Delete a history item by providing the parameters bellow.

| Parameter | Description                      |
| --------- | -------------------------------- |
| historyId | The given Id of the history item |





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