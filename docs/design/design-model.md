🍳 Whats_Cookin — Domain Model Document
A foundational design document where we define the core entities, relationships,
and conceptual structure of the backend system.



1. Purpose of This Document
   This document captures how we understand the domain for the Whats_Cookin application. 
   It outlines the essential concepts, data structures, and relationships that will shape the backend. 
   We are using this as the blueprint for:

our database design

our API structure

our service logic

future feature expansion

onboarding anyone who collaborates with us

This is a living document, and we will update it as the application evolves.



2. Core Domain Concepts
   Whats_Cookin is a recipe‑sharing platform where users can create, browse, and interact with recipes. 
   The domain revolves around a few key entities that we’ve identified:

Recipe

Ingredient

User

Media (images, videos)

Category (future)

Comment (future)

Rating (future)

These represent the “nouns” of our system.



3. Entity Definitions and Fields

   3.1 Recipe
   A recipe is the central object in our application. It represents a complete cooking creation shared by a user.

Fields

id

title

description

instructions

createdAt

updatedAt

createdBy (User)

ingredients (List<Ingredient>)

media (List<Media>)

categories (List<Category>) (future)

averageRating (future)


3.2 Ingredient
An ingredient represents a single component used in a recipe.

Fields

id

name

quantity

recipe (Recipe)


3.3 User
A user represents someone who interacts with the platform and creates recipes.

Fields

id

username

email

passwordHash

profileImageUrl (future)

recipes

favorites (future)


3.4 Media
Media represents images or videos uploaded for a recipe.

Fields

id

fileName

fileType

fileSize

url

recipe

uploadedAt


3.5 Category (Future Feature)
A category helps classify recipes (e.g., Vegan, Dessert, Quick Meals).

Fields

id

name

recipes


3.6 Comment (Future Feature)
A comment represents user feedback on a recipe.

Fields

id

content

createdAt

user

recipe


3.7 Rating (Future Feature)
A rating represents a user’s score for a recipe.

Fields

id

value

user

recipe


4. Entity Relationships
   4.1 Relationship Diagram (ASCII)
   Code
   User (1) ──── (M) Recipe ──── (M) Media
                        │
                        └─── (M) Ingredient

    Recipe (M) ──── (M) Category

    Recipe (1) ──── (M) Comment ──── (1) User

    Recipe (1) ──── (M) Rating ──── (1) User 

4.2 Relationship Summary
One User can create many Recipes

One Recipe can have many Ingredients

One Recipe can have many Media files

Recipes and Categories will have a many‑to‑many relationship

One Recipe can have many Comments

One Recipe can have many Ratings

One User can leave many comments and ratings


5. Domain Rules (Business Logic Concepts)

   5.1 Recipe Rules
   A recipe must have a title

A recipe must have at least one ingredient

A recipe must belong to a user

A recipe may have zero or more media files


5.2 Ingredient Rules
Ingredients must belong to a recipe

Ingredient names cannot be empty


5.3 User Rules
Email must be unique

Passwords must be stored as hashes

A user may create multiple recipes


5.4 Media Rules
Only supported file types are allowed

File size limits apply

Media must be linked to a recipe


6. Future Domain Extensions
   These are features we plan to add later:

Favorites system

Recipe versioning

User profiles

Social features (likes, follows)

Meal planning

Shopping list generation


7. Domain Model Stability
   We consider the following entities stable:

Recipe

Ingredient

User

Media

These entities are flexible and may evolve:

Category

Comment

Rating


8. Next Steps
   Based on this domain model, the next documents we plan to create are:

API Endpoints Specification

Backend Requirements

Entity Relationship Diagram

Development Roadmap

These will build directly on the foundation we’ve defined here.