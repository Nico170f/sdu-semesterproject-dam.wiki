# Digital Asset Management (DAM) API Documentation

## Overview 
This API provides endpoints for managing digital assets, allowing users to upload, retrieve, update, and delete assets. The system integrates with the webshop and supports authentication, metadata handling, and asset categorization.


# Base URL
*This depends on where the backend is hosted, edit it accordingly.*
```bash
http://<Host>:<Port>/api/v1
```

# Authentication
All API requests must include the shared secret in the `Authorization` header. Format your request as follows:
```bash
Authorization: Bearer <your-token>
```


## Endpoints

| Method        | Endpoint         | Description   |
| ------------- |------------------| -----------   |
| GET           | /assets/{ID}     | Gets an asset group by it's id    |
| GET           | /image/{ImageUUID}     | Gets the image with the provided UUID |

 
---

### 1. Assets
Get an asset group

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
    "icon": "6b4ecc35-f687-4484-a0e5-368206b584d3",
    "images": [
        "1a341236-871d-4774-8016-ca5c837586f6",
        "28ea7ca0-e518-49ca-b5f8-f0ff2a661e73",
        "db9654f1-c5b4-49f4-a8cc-e76a50f27f89"
    ]
}
```



### 2. Images
Get an image

#### Request
```bash
GET /image/{ImageUUID}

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
iVBORw0KGgoAAAANSUhEUgAAAOEAAADhCAYAAAD6+...
```




/{ID}?type=logo
