🍳 Whats_Cookin — API Endpoints Specification
A detailed outline of the REST API endpoints we plan to implement for the Whats_Cookin backend.


1. Purpose of This Document
   This document defines the API endpoints that our backend will expose. These endpoints represent the actions users and clients can perform, such as creating recipes, uploading media, or managing user accounts.

Our goal is to create a clean, consistent, and scalable API that aligns with the domain model we’ve already defined. This specification will guide our controller layer and ensure our backend remains organized as the project grows.



2. General API Design Principles
   We are designing our API around the following principles:


RESTful structure

Clear, predictable URLs

Consistent request/response formats

Use of JSON for all payloads

Meaningful HTTP status codes

Separation of concerns (recipes, users, media, etc.)

Future‑proofing for authentication, pagination, and filtering



3. Base URL
   All endpoints will be prefixed with:
   /api/v1



4. Recipe Endpoints
   4.1 Create a Recipe
   POST /api/v1/recipes

Request Body (JSON)

json
{
    "title": "String",
    "description": "String",
    "instructions": "String",
    "ingredients": [
        { "name": "String", "quantity": "String" }
    ]
}

Responses:

201 Created — recipe created

400 Bad Request — validation error


4.2 Get a Recipe by ID
    GET /api/v1/recipes/{id}

Responses

200 OK — returns recipe

404 Not Found — recipe does not exist


4.3 Get All Recipes
    GET /api/v1/recipes

Query Parameters (future)

    category

    search

    sort

    page

    size

    Responses

200 OK — returns list of recipes


4.4 Update a Recipe
    PUT /api/v1/recipes/{id}

Request Body
Same structure as create.

Responses

200 OK — updated

404 Not Found

400 Bad Request

4.5 Delete a Recipe
DELETE /api/v1/recipes/{id}

Responses

204 No Content

404 Not Found



5. Ingredient Endpoints
   Ingredients are managed through recipes, so we won’t create standalone ingredient endpoints yet.

Future possibility:

POST /recipes/{id}/ingredients

DELETE /recipes/{id}/ingredients/{ingredientId}



6. Media Endpoints (Images & Videos)
   6.1 Upload Image
   POST /api/v1/recipes/{id}/media/image

Request

Multipart form data

Field: file

Responses

201 Created

400 Bad Request

404 Not Found

6.2 Upload Video
POST /api/v1/recipes/{id}/media/video

Same structure as image upload.

6.3 Get Media for a Recipe
GET /api/v1/recipes/{id}/media



7. User Endpoints
   7.1 Register User
   POST /api/v1/users/register

Request Body

json
{
"username": "String",
"email": "String",
"password": "String"
}
7.2 Login User
POST /api/v1/users/login

Request Body

json
{
    "email": "String",
    "password": "String"
}
Response

JWT token (future)


7.3 Get User Profile
GET /api/v1/users/{id}




8. Future Endpoints
   8.1 Comments
   POST /recipes/{id}/comments

GET /recipes/{id}/comments


8.2 Ratings
POST /recipes/{id}/ratings

GET /recipes/{id}/ratings


8.3 Favorites
POST /users/{id}/favorites/{recipeId}

GET /users/{id}/favorites


8.4 Categories
GET /categories

GET /categories/{id}/recipes



9. Error Handling Structure
   We will return consistent error responses:

json
{
    "timestamp": "2026-04-30T20:15:00Z",
    "status": 400,
    "error": "Bad Request",
    "message": "Title cannot be empty",
    "path": "/api/v1/recipes"
}
