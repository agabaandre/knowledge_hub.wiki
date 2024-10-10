# API Documentation for Africa CDC Knowledge Hub

Welcome to the API documentation for the Africa CDC Knowledge Hub. This API provides various endpoints for user interaction, resource management, and system integration. Users are required to authenticate using secured tokens to access these endpoints.

## 5.1 Authentication

All API endpoints require a token for authentication. Obtain a token via the login endpoint.

### Authentication Request Headers
- **Authorization**: Bearer `<token>`

Ensure the token is included in the Authorization header for all secured endpoints.

---

## 5.2 User Endpoints

### 5.2.1 Login
#### POST `/auth/login`
Authenticate and receive an access token.

- **Request Body**:
    ```json
    {
        "username": "string",
        "password": "string"
    }
    ```
- **Response**:
    ```json
    {
        "token": "your_access_token"
    }
    ```

### 5.2.2 Get User Profile
#### GET `/user/profile`
Retrieve the authenticated user's profile information.

- **Headers**:
    - `Authorization: Bearer <token>`
- **Response**:
    ```json
    {
        "id": "string",
        "username": "string",
        "email": "string",
        "firstName": "string",
        "lastName": "string"
    }
    ```

---

## 5.3 Resource Endpoints

### 5.3.1 List Resources
#### GET `/resources`
Fetch a list of resources.

- **Headers**:
    - `Authorization: Bearer <token>`
- **Query Parameters**:
    - `page` (optional): Page number
    - `limit` (optional): Items per page
- **Response**:
    ```json
    [
        {
            "id": "string",
            "title": "string",
            "author": "string",
            "publicationDate": "date",
            "description": "string"
        },
        ...
    ]
    ```

### 5.3.2 Get Resource Details
#### GET `/resources/{id}`
Retrieve details for a specific resource.

- **Headers**:
    - `Authorization: Bearer <token>`
- **Path Parameters**:
    - `id`: Resource ID
- **Response**:
    ```json
    {
        "id": "string",
        "title": "string",
        "author": "string",
        "publicationDate": "date",
        "description": "string",
        "categories": ["string", ...]
    }
    ```

### 5.3.3 Create Resource
#### POST `/resources`
Create a new resource.

- **Headers**:
    - `Authorization: Bearer <token>`
- **Request Body**:
    ```json
    {
        "title": "string",
        "author": "string",
        "publicationDate": "date",
        "description": "string",
        "categories": ["string", ...]
    }
    ```
- **Response**:
    ```json
    {
        "id": "string",
        "message": "Resource created successfully."
    }
    ```

### 5.3.4 Update Resource
#### PUT `/resources/{id}`
Update an existing resource.

- **Headers**:
    - `Authorization: Bearer <token>`
- **Path Parameters**:
    - `id`: Resource ID
- **Request Body**:
    ```json
    {
        "title": "string",
        "author": "string",
        "publicationDate": "date",
        "description": "string",
        "categories": ["string", ...]
    }
    ```
- **Response**:
    ```json
    {
        "message": "Resource updated successfully."
    }
    ```

### 5.3.5 Delete Resource
#### DELETE `/resources/{id}`
Delete a resource.

- **Headers**:
    - `Authorization: Bearer <token>`
- **Path Parameters**:
    - `id`: Resource ID
- **Response**:
    ```json
    {
        "message": "Resource deleted successfully."
    }
    ```

---

## 5.4 Error Handling

All API endpoints return standard HTTP status codes:

- **200 OK**: Success
- **401 Unauthorized**: Invalid or missing token
- **404 Not Found**: Resource not found
- **500 Internal Server Error**: Server encountered an error

For more information, refer to the [Swagger Documentation](https://khub.africacdc.org/demo/api/documentation).
