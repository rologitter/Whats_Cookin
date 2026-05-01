🍳 Whats_Cookin — Backend Requirements
A comprehensive outline of the functional and non‑functional requirements for the Whats_Cookin backend.



1. Purpose of This Document
   This document defines the backend requirements for the Whats_Cookin application. It describes what the backend must do, how it should behave, and the standards we want to follow as we build a scalable, maintainable, and production‑ready system.

These requirements guide our architecture, our API design, and our development roadmap. They also help us stay aligned as collaborators working toward a shared learning and development goal.



2. Scope of Backend
   The backend will be responsible for:

Managing recipes, ingredients, users, and media

Exposing RESTful API endpoints

Handling authentication and authorization (future)

Persisting data in a relational database

Managing file uploads (images and videos)

Enforcing validation and business rules

Supporting future features like comments, ratings, and categories



3. Functional Requirements
   3.1 Recipe Management
   The backend must allow users to:

Create recipes with title, description, instructions, and ingredients

Retrieve recipes individually or in lists

Update recipes

Delete recipes

Search recipes (future)

Filter recipes by category, tags, or keywords (future)

Each recipe must include:

At least one ingredient

A valid title

A reference to the user who created it


3.2 Ingredient Management
Ingredients are tied to recipes. The backend must:

Store ingredient name and quantity

Associate ingredients with a recipe

Allow ingredients to be updated when a recipe is updated


3.3 User Management
The backend must support:

User registration

User login

Password hashing

Retrieving user profiles

Future enhancements:

Profile pictures

Favorites

Following other users


3.4 Media Management (Images & Videos)
The backend must allow:

Uploading images for recipes

Uploading short videos (future)

Storing metadata (file type, size, URL)

Associating media with a recipe

Validating file types and size limits

Future enhancements:

Cloud storage (AWS S3, Azure Blob)

Video transcoding


3.5 Comments (Future)
Users should be able to:

Add comments to recipes

Retrieve comments for a recipe


3.6 Ratings (Future)
Users should be able to:

Rate recipes (1–5 stars)

Update their rating

View average rating for a recipe


3.7 Categories & Tags (Future)
The backend should support:

Assigning categories to recipes

Browsing recipes by category

Adding tags for flexible filtering




4. Non‑Functional Requirements
   4.1 Security
   The backend must:

Hash passwords using a secure algorithm

Validate all input

Protect endpoints with authentication (future JWT)

Enforce authorization rules (future roles)


4.2 Performance
The backend should:

Return recipe lists efficiently

Support pagination for large datasets

Handle media uploads without blocking other operations


4.3 Scalability
The backend should be designed to scale by:

Using stateless REST APIs

Supporting cloud‑based storage for media

Allowing horizontal scaling in the future


4.4 Maintainability
We will maintain a clean architecture:

Controllers → handle HTTP requests

Services → contain business logic

Repositories → handle database access

DTOs → shape API responses

Mappers → convert between entities and DTOs

This structure keeps the codebase organized and easy to extend.


4.5 Reliability
The backend must:

Handle errors gracefully

Return consistent error responses

Log important events and failures


4.6 Data Integrity
The backend must enforce:

Required fields

Valid relationships (e.g., ingredients must belong to a recipe)

Unique constraints (e.g., user email)




5. Technology Requirements
   5.1 Programming & Frameworks
   Java 25

Spring Boot (Web, JPA, Validation)

Maven


5.2 Database
H2 for development

PostgreSQL for production


5.3 Media Storage
Local storage initially

Cloud storage in future versions


5.4 API Format
JSON request/response

RESTful conventions



6. Error Handling Requirements
   The backend must return structured error responses:

json
{
    "timestamp": "2026-04-30T20:30:00Z",
    "status": 400,
    "error": "Bad Request",
    "message": "Title cannot be empty",
    "path": "/api/v1/recipes"
}



7. Logging Requirements
   The backend should log:

Errors

Failed authentication attempts

Media upload failures

Unexpected exceptions

Future enhancements:

Structured logging

Cloud‑based log aggregation



8. Future Enhancements
   We plan to expand the backend to support:


Meal planning

Shopping list generation

Analytics (popular recipes, trending tags)