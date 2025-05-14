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
| GET           | /assets/{assetId}    | None | Retrieves an asset by its UUID |
| GET           | /assets/{assetId} | int width, int height | Gets a resized asset with padding based on width and height |
| GET           | /products/{productId}/{priority}    | None | Get a product asset by it's priority |
| GET           | /products/{productId}/count    | None | Get the total number of assets for a product |
| GET           | /products/{productId}/assets    | None | List all asset IDs associated with a specific product |


 
### Internal endpoints
#### /assets
| Method        | Endpoint         | Parameters   | Description   |
| ------------- |------------------| -----------   | -----------   |
| POST          | /assets    | None | Upload a new asset    |
| GET           | /assets    | Size (Optional), Page (Optional) | Get all assets (optionally with pagination and search filters) |
| PUT           | /assets/{assetId}    | None | Fully update an asset by ID |
| PATCH         | /assets/{assetId}    | None | Patches an asset by it's ID |
| DELETE        | /assets/{assetId}    | None | Deletes an asset by it's ID |
| GET           | /assets/{assetId}/tags| None | Gets all tags associated with an image |
| GET           | /assets/{assetId}/tags/gallery | None | Gets all tags that are not already associated with an asset |
| POST          | /assets/{assetId}/tags/{tagId} | None | Adds a tag by it's ID to an image |
| DELETE        | /assets/{assetId}/tags/{tagId} | None | Removes a tag from an image |
| GET           | /assets/search    | Size, Page, Search Text (Optional) | Gets a paginated list of image IDs filtered by search query |

#### /tags
| Method        | Endpoint         | Parameters   | Description   |
| ------------- |------------------| -----------   | -----------   |
| GET           | /tags    | None | Get all available tags |
| POST          | /tags    | None | Creates a new tag |
| DELETE        | /tags/{tagId}    | None | Deletes a tag |

#### /products
| Method        | Endpoint         | Parameters   | Description   |
| ------------- |------------------| -----------   | -----------   |
| GET           | /products    | None | Get all products |
| POST          | /products/add    | None | Adds a new product |
| GET           | /products/{productId}    | None | Get a product by it's ID |
| GET           | /products/{productId}/assets/gallery    | None | Gets all images that are not associated with a specific product. |
| POST          | /products/{productId}/assets    | None | Associate an existing asset with a product |
| DELETE        | /products/{productId}/assets/{assetId} | None | Remove an asset from a product |
| PATCH         | /products/{productId}/assets/{assetId} | None | Update relationship metadata (like priority) between product and asset |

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
