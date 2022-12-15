<a name="Feature0"/>

## FEATURE 0: USER AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Authentication required",
        "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Forbidden",
        "statusCode": 403
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/users/my
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "id": 1,
        "first_name": "John",
        "last_name": "Smith",
        "email": "john.smith@gmail.com",
        "preview_image": "url"
        "hashed_password": "",
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36"
    }
    ```

### Get the User details by user id

Returns the information about a user. 

- Require Authentication: False
- Request

  - Method: GET
  - URL: /api/users/:userid
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "id": 1,
        "first_name": "John",
        "last_name": "Smith",
        "email": "john.smith@gmail.com",
        "preview_image": "url"
    }
    ```

### Log In a User

Logs in a valid user with valid credentials and returns the session user information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/users/login
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "credential": "john.smith@gmail.com",
        "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "id": 1,
        "first_name": "John",
        "last_name": "Smith",
        "email": "john.smith@gmail.com",
        "preview_image": "url"
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Invalid credential",
        "statusCode": 401
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Validation error",
        "statusCode": 401,
        "errors": {
            "email": "Email is required",
            "password": "Password is required"
        }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the session user, and returns the session user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/users/signup
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "id": 1,
        "first_name": "John",
        "last_name": "Smith",
        "email": "john.smith@gmail.com",
        "preview_image": "url"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "id": 1,
        "first_name": "John",
        "last_name": "Smith",
        "email": "john.smith@gmail.com",
        "preview_image": "url"
    }
    ```

- Error response: User already exists with the specified email

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "User already exists",
        "statusCode": 403,
        "errors": {
            "email": "User with that email already exists"
        }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Validation error",
        "statusCode": 400,
        "errors": {
            "email": "Invalid email",
            "first_name": "First Name is required",
            "last_name": "Last Name is required"
        }
    }
    ```
<a name="Feature1"/>

## FEATURE 1: PRODUCTS FEATURE

### Get all products

Returns all the products

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/products
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "Products": [
            {
                 "id": 2,
                 "preview_image": "url",
                 "title": "Big Letter Nectlace by CaitlynMinimalist",
                 "price": 22.05,
                 "original_price": 31.50,
                 "sold_num": 2,
                 "Vendor": {
                     "id": 2,
                     "shop_name": "Caitlyn Minimalist",
                 }
            },
        ]
    }
    ```

### Get all Products in a specific category

Returns all the products belonging to the category.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/catrgories/:categotyId/products
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "Products": [
            {
                 "id": 2,
                 "user_id": 2,
                 "preview_image": "url",
                 "title": "Big Letter Necklace by CaitlynMinimalist",
                 "price": 22.05,
                 "original_price": 31.50,
                 "sold_num": 2,
                 "shipping_fee": 0,
                 "delivery_days": 5,
                 "created_at": "2021-11-19 20:39:36",
                 "updated_at": "2021-11-19 20:39:36",
                 "Vendor": {
                     "id": 2,
                     "shop_name": "Caitlyn Minimalist",
                 }
            },
        ]
    }
    ```


### Get all Products from a specific vendor

Returns all the products belonging to the same vendor

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/shop/:userId/products
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
     ```json
      {
        "Products": [
            {
                 "id": 2,
                 "user_id": 2,
                 "preview_image": "url",
                 "title": "Big Letter Necklace by CaitlynMinimalist",
                 "price": 22.05,
                 "original_price": 31.50,
                 "sold_num": 2,
                 "shipping_fee": 0,
                 "delivery_days": 5,
                 "created_at": "2021-11-19 20:39:36",
                 "updated_at": "2021-11-19 20:39:36",
            }
         ]
      }
     ```

### Get details of a Product from an Id

Returns the details of a product specified by its id.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/products/:productId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "id": 2,
        "user_id": 2,
        "preview_image": "url",
        "title": "Big Letter Necklace by CaitlynMinimalist",
        "price": 22.05,
        "original_price": 31.50,
        "Inventory": 20,
        "sold_num": 2,
        "desc": "Matte Gold Chunky Knot Earrings | Stylish Earrings | Dainty Minimalist Earrings | Elegant Gold Earrings",
        "shipping_fee": 0,
        "delivery_days": 5,
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
        "Images": [
            {
                "id": 1,
                "URL": "url",
                "created_at": "2021-11-19 20:39:36",
                "updated_at": "2021-11-19 20:39:36"
            }
        ],
        "Category": {
            "id": 1,
            "name": 2,
            "preview_image": "image"
        }
        "Vendor": {
            "id": 2,
            "shop_name": "CaitlynMinimalist",
            "first_name": "John",
            "last_name": "Smith",
            "preview_image": "url"
        }
    }        
    ```

- Error response: Couldn't find a Product with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Product

Creates and returns a new product.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/products
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "preview_image": "url",
        "title": "Big Letter Necklace by CaitlynMinimalist",
        "price": 22.05,
        "original_price": 31.50,
        "Inventory": 20,
        "desc": "Matte Gold Chunky Knot Earrings | Stylish Earrings | Dainty Minimalist Earrings | Elegant Gold Earrings",
        "shipping_fee": 0,
        "delivery_days": 5,
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "id": 2,
        "user_id": 2,
        "preview_image": "url",
        "title": "Big Letter Necklace by CaitlynMinimalist",
        "price": 22.05,
        "original_price": 31.50,
        "Inventory": 20,
        "sold_num": 0,
        "desc": "Matte Gold Chunky Knot Earrings | Stylish Earrings | Dainty Minimalist Earrings | Elegant Gold Earrings",
        "shipping_fee": 0,
        "delivery_days": 5,
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
        "Images": [
            {
                "id": 1,
                "URL": "url",
                "created_at": "2021-11-19 20:39:36",
                "updated_at": "2021-11-19 20:39:36"
            }
        ],
        "Category": {
            "id": 1,
            "name": 2,
            "preview_image": "image"
        }
        "Vendor": {
            "id": 2,
            "shop_name": "CaitlynMinimalist",
            "first_name": "John",
            "last_name": "Smith",
            "preview_image": "url"
        }
    }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": {
           "preview_image": "Image is required",
           "title": "title is required",
           "price": "price is required",
           "Inventory": "Inventory is required",
           "desc": "Description is required",
           "shipping_fee": "Shipping fee is required",
           "delivery_days": "Delivery-days is required",
        }
    }
    ```

### Edit a Product

Updates and returns an existing product.

- Require Authentication: true
- Require proper authorization: Product must belong to the current user
- Request

  - Method: PUT
  - URL: /api/carts/:
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "preview_image": "url",
        "title": "Big Letter Necklace by CaitlynMinimalist",
        "price": 22.05,
        "original_price": 31.50,
        "Inventory": 20,
        "desc": "Matte Gold Chunky Knot Earrings | Stylish Earrings | Dainty Minimalist Earrings | Elegant Gold Earrings",
        "shipping_fee": 0,
        "delivery_days": 5,
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "id": 2,
        "user_id": 2,
        "preview_image": "url",
        "title": "Big Letter Necklace by CaitlynMinimalist",
        "price": 22.05,
        "original_price": 31.50,
        "Inventory": 20,
        "sold_num": 0,
        "desc": "Matte Gold Chunky Knot Earrings | Stylish Earrings | Dainty Minimalist Earrings | Elegant Gold Earrings",
        "shipping_fee": 0,
        "delivery_days": 5,
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
        "Images": [
            {
                "id": 1,
                "URL": "url",
                "created_at": "2021-11-19 20:39:36",
                "updated_at": "2021-11-19 20:39:36"
            }
        ],
        "Category": {
            "id": 1,
            "name": 2,
            "preview_image": "image"
        }
        "Vendor": {
            "id": 2,
            "shop_name": "CaitlynMinimalist",
            "first_name": "John",
            "last_name": "Smith",
            "preview_image": "url"
        }
    }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": 
        {
           "preview_image": "Image is required",
           "title": "title is required",
           "price": "price is required",
           "Inventory": "Inventory is required",
           "desc": "Description is required",
           "shipping_fee": "Shipping fee is required",
           "delivery_days": "Delivery-days is required",
        }
    }
    ```

- Error response: Couldn't find a prodcut with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Product couldn't be found",
        "statusCode": 404
    }
    ```

### Delete a Product

Deletes an existing product.

- Require Authentication: true
- Require proper authorization: Product must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/products/:productId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Successfully deleted",
        "statusCode": 200
    }
    ```

- Error response: Couldn't find a Product with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Product couldn't be found",
        "statusCode": 404
    }
    ```


<a name="Feature2"/>

## FEATURE 1: SHOPPING CART FEATURE

### Get details of the session shopping cart

Returns all the products in the current shopping cart

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/carts
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
            "id": 1
            "session_id": 1
            "Products": [
                        {
                        "preview_image": "url",
                        "title": "Big Letter Nectlace by CaitlynMinimalist",
                        "price": 22.05,
                        "original_price": 31.50,
                        "sold_num": 2,
                        "delivery_days": 2
                        "quantity": 2,
                        "Vendor": {
                             "id": 2,
                             "shop_name": "Caitlyn Minimalist",
                             "preview_image": "url",
                        }
                  }
             ]
    }
    ```


### Create a cart session

Creates and returns a new shopping cart session.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/carts
  - Headers:
    - Content-Type: application/json
  - Body: none

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "id": 2,
        "customer_id": 2,
        "amount": 0
    }
    ```

- Error Response: Shopping session exists with current user

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
{
    "message": "Cart session already exists",
    "statusCode": 403,
    "errors": {
        "customer_id": "This customer's cart session already exists"
    }
}
    ```

### Edit a Product

Updates and returns an existing product.

- Require Authentication: true
- Require proper authorization: Product must belong to the current user
- Request

  - Method: PUT
  - URL: /api/products/:productId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "preview_image": "url",
        "title": "Big Letter Necklace by CaitlynMinimalist",
        "price": 22.05,
        "original_price": 31.50,
        "Inventory": 20,
        "desc": "Matte Gold Chunky Knot Earrings | Stylish Earrings | Dainty Minimalist Earrings | Elegant Gold Earrings",
        "shipping_fee": 0,
        "delivery_days": 5,
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "id": 2,
        "user_id": 2,
        "preview_image": "url",
        "title": "Big Letter Necklace by CaitlynMinimalist",
        "price": 22.05,
        "original_price": 31.50,
        "Inventory": 20,
        "sold_num": 0,
        "desc": "Matte Gold Chunky Knot Earrings | Stylish Earrings | Dainty Minimalist Earrings | Elegant Gold Earrings",
        "shipping_fee": 0,
        "delivery_days": 5,
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
        "Images": [
            {
                "id": 1,
                "URL": "url",
                "created_at": "2021-11-19 20:39:36",
                "updated_at": "2021-11-19 20:39:36"
            }
        ],
        "Category": {
            "id": 1,
            "name": 2,
            "preview_image": "image"
        }
        "Vendor": {
            "id": 2,
            "shop_name": "CaitlynMinimalist",
            "first_name": "John",
            "last_name": "Smith",
            "preview_image": "url"
        }
    }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": 
        {
           "preview_image": "Image is required",
           "title": "title is required",
           "price": "price is required",
           "Inventory": "Inventory is required",
           "desc": "Description is required",
           "shipping_fee": "Shipping fee is required",
           "delivery_days": "Delivery-days is required",
        }
    }
    ```

- Error response: Couldn't find a prodcut with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Product couldn't be found",
        "statusCode": 404
    }
    ```

### Delete a Product

Deletes an existing product.

- Require Authentication: true
- Require proper authorization: Product must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/products/:productId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Successfully deleted",
        "statusCode": 200
    }
    ```

- Error response: Couldn't find a Product with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Product couldn't be found",
        "statusCode": 404
    }
    ```