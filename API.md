# Digital Asset Management (DAM) API Documentation

## Overview 
This API provides endpoints for managing digital assets, allowing users to upload, retrieve, update, and delete assets. The system integrates with the webshop and supports authentication, metadata handling, and asset categorization.


# Base URL
*This depends on where the backend is hosted, edit it accordingly.*
```bash
http://localhost:XXXX/api/v1
```

# Authentication
The API uses JWT authentication. Include the token in the Authorization header:
```bash
Authorization: Bearer <your-token>
```


## Endpoints

Table here

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |



### 1. Assets





## Methods

Uploading an asset
POST /api/assets/upload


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

