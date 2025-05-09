# Digital Asset Management (DAM) API Documentation

## Overview 
This API provides endpoints for managing digital assets, allowing users to upload, retrieve, update, and delete assets. The system integrates with the webshop and supports authentication, metadata handling, and asset categorization.


# Base URL
*This depends on where the backend is hosted, edit it accordingly.*
```bash
http://<Host>:<Port>/api/v1
```

# ~~Authentication~~
~~All API requests must include the shared secret in the `Authorization` header. Format your request as follows:~~
```bash
Authorization: Bearer <your-token>
```


## Endpoints

### Public endpoints
| Method        | Endpoint         | Parameters   | Description   |
| ------------- |------------------| -----------   | -----------   |
| POST           | /assets    | None | Upload a new asset    |
| POST           | /assets    | None | Upload a new asset    |
| POST           | /assets    | None | Upload a new asset    |
| POST           | /assets    | None | Upload a new asset    |
| GET           | /image/{ID}       | Width, Height | Gets an image by ID. If the supplied ID is the product ID, the product icon will be returned. |
 
### Internal endpoints
| Method        | Endpoint         | Parameters   | Description   |
| ------------- |------------------| -----------   | -----------   |
| GET           | /assets/{ProductID}    | None | Gets the images associated with the product ID.    |




---

### 1. Assets
Get images associated with product ID

#### Request
```bash
GET /assets/{ProductId}

Headers:
Authorization: Bearer <token>
```

#### Example Response

#### Headers
```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-cache
Content-Length: 256
```

#### Body
```json
{
    "images": [
        "1a341236-871d-4774-8016-ca5c837586f6",
        "28ea7ca0-e518-49ca-b5f8-f0ff2a661e73",
        "db9654f1-c5b4-49f4-a8cc-e76a50f27f89"
    ]
}
```



### 2. Images
Get an image from either the product or image ID

#### Request
```bash
GET /image/{ID}

Headers:
Authorization: Bearer <token>
```


### Example Response
#### Headers
```http
HTTP/1.1 200 OK
Content-Type: image/png
Content-Length: 204857
Cache-Control: no-cache
```



```
iVBORw0KGgoAAAANSUhEUgAAAOEAAADhCAYAAAD6+... (The image)
```




/{ID}?type=logo
