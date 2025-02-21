# Digital Asset Management (DAM) API Documentation

## Overview 
This API provides endpoints for managing digital assets, allowing users to upload, retrieve, update, and delete assets. The system integrates with the webshop and supports authentication, metadata handling, and asset categorization.


# Base URL
*This depends on where the backend is hosted, edit it accordingly.*
```bash
http://localhost:XXXX/api/v1
```

# Authentication
All API requests must include the shared secret in the `Authorization` header. Format your request as follows:
```bash
Authorization: Bearer <your-token>
```


## Endpoints

| Method        | Endpoint         | Description   |
| ------------- |------------------| -----------   |
| POST          | /assets          | Adds a new asset      |
| DELETE        | /assets          | Deletes an asset and it's members|
| GET           | /assets/{ID}     | Gets an asset group by it's id|
| GET           | /assets/{ID}/{ID}     | Gets an asset member by it's ID and the ID of the asset group group |
| PUT           | /assets/{ID}/{ID}     | Updates an asset member by it's ID and the ID of the new asset |
 
---

### 1. Assets
Upload an Asset

#### Request
```bash
POST /api/assets/upload
```
```bash
Request headers:
Authorization: Bearer <token>
Content-Type: multipart/form-data
```


#### Response
```json
{
    "Option1": "",
    "Option2": ""
}
```


### POST /assets
**Description**
Uploading an asset

### GET /assets{id}
**Parameters**
String id

**Description**
Getting an asset from a unique product ID

### GET /assets{tag}
**Parameters**
String tag

**Description**
Getting a single or multiple assets from a product tag

### PUT /assets{id}
**Parameters**
String id

**Description**
Updating an asset from a unique product ID.

### DELETE /assets{id}
**Parameters**
String id

**Description**
Deleting a single asset from a unique product ID.

