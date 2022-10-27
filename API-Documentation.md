## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/users
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
      }
    }
    ```

## Shops

### Get all Shops

Returns all the shops.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/shops
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Shops": [
        {
          "id": 1,
          "owner_id": 1,
          "name": "App Academy",
          "description": "Place where web developers are created",
          "shop_image_url": "image url"
        }
      ]
    }
    ```

### Get details of a Shop from an id

Returns the details of a shop specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/shops/:shopId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "ownerId": 1,
      "name": "App Academy",
      "description": "Place where web developers are created",
      "merch": [list of merch],
      "shop_image_url": "image.jpg"
    }
    ```


### Create a Shop

Creates and returns a new shop.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/shops
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "App Academy",
      "description": "Place where web developers are created",
      "owner_id": 1,
      "shop_image_url": "image.jpg"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "name": "App Academy",
      "description": "Place where web developers are created",
      "owner_id": 1,
      "shop_image_url": "image.jpg"
    }
    ```

### Edit a Shop

Updates and returns an existing spot.

* Require Authentication: true
* Require proper authorization: Shop must belong to the current user
* Request
  * Method: PUT
  * URL: /api/shops/:shopId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "App Academy",
      "description": "Place where web developers are created",
      "owner_id": 1,
      "shop_image_url": "image.jpg"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "name": "App Academy",
      "description": "Place where web developers are created",
      "owner_id": 1,
      "shop_image_url": "image.jpg"
    }
    ```

### Delete a Shop

Deletes an existing shop.

* Require Authentication: true
* Require proper authorization: Shop must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/shops/:shopId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```



## Merchandise

### Get all Merchandise

Returns all the shops.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/merch
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "merch": [
        {
          "id": 1,
          "owner_id": 1,
          "name": "App Academy",
          "description": "Place where web developers are created",
          "merch_image_url": "image url",
          "shop_id": 1
        }
      ]
    }
    ```

### Get details of a Merchandise from an id

Returns the details of a merchandise specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/merch/:merchId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "owner_id": 1,
          "name": "App Academy",
          "description": "Place where web developers are created",
          "merch_image_url": "image url",
          "shop_id": 1
    }
    ```


### Create Merchandise

Creates and returns new Merch.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/merch
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "owner_id": 1,
          "name": "App Academy",
          "description": "Place where web developers are created",
          "merch_image_url": "image url",
          "shop_id": 1
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "owner_id": 1,
          "name": "App Academy",
          "description": "Place where web developers are created",
          "merch_image_url": "image url",
          "shop_id": 1
    }
    ```

### Edit Merchandise

Updates and returns an existing Merchandise.

* Require Authentication: true
* Require proper authorization: Merchandise must belong to the current user
* Request
  * Method: PUT
  * URL: /api/merch/:merchId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "owner_id": 1,
          "name": "App Academy",
          "description": "Place where web developers are created",
          "merch_image_url": "image url",
          "shop_id": 1
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "owner_id": 1,
          "name": "App Academy",
          "description": "Place where web developers are created",
          "merch_image_url": "image url",
          "shop_id": 1
    }
    ```

### Delete Merchandise

Deletes an existing Merchandise.

* Require Authentication: true
* Require proper authorization: Merchandise must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/merch/:merchId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

