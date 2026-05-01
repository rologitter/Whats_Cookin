📘 Whats_Cookin — Entity Relationship Diagram (ERD) Document
This document defines the entity relationships that shape the data model for the Whats_Cookin backend. It merges our original entity‑relationship notes with the expanded ERD structure to create a single, complete reference for database design, JPA mappings, and backend architecture.



1. Purpose
   We created this document to:

Clearly describe how entities relate to each other

Support accurate database schema design

Guide our JPA/Hibernate entity mappings

Maintain a shared understanding of the data model

Provide a foundation for future features

This is a living document and will evolve as Whats_Cookin grows.



2. Core Entities
   Our system revolves around the following primary entities:

User

Recipe

Ingredient

Media

Future entities include:

Category

Comment

Rating

These entities reflect the core functionality of Whats_Cookin and support future expansion.



3. High-Level ERD (ASCII)
             text
             User
               │ 1
               │ 
               │ M
             Recipe
            /  |  \
           M   M    M
           |   |    |
 Ingredient  Media   Comment
                         \
                        Rating

Recipe (M) ─── (M) Category
User (1)  ─── (M) Comment
User (1)  ─── (M) Rating
User (1)  ─── (M) Recipe

4. Relationship Details
   4.1 User ↔ Recipe
   Type: One‑to‑Many

Meaning: A user can create many recipes; each recipe belongs to one user.

Notes: Establishes authorship and ownership.

4.2 Recipe ↔ Ingredient
Type: One‑to‑Many

Meaning: A recipe contains multiple ingredients; each ingredient belongs to one recipe.

Notes: Ingredients do not exist independently.

4.3 Recipe ↔ Media
Type: One‑to‑Many

Meaning: A recipe can have multiple media files (images/videos).

Notes: Media is always tied to a recipe.

4.4 Recipe ↔ Category (Future)
Type: Many‑to‑Many

Meaning: Recipes can belong to multiple categories; categories can contain multiple recipes.

Notes: Requires a join table.

4.5 Recipe ↔ Comment (Future)
Type: One‑to‑Many

Meaning: A recipe can have many comments.

Notes: Comments are tied to both a recipe and a user.

4.6 User ↔ Comment (Future)
Type: One‑to‑Many

Meaning: A user can write many comments.

Notes: Supports community interaction.

4.7 Recipe ↔ Rating (Future)
Type: One‑to‑Many

Meaning: A recipe can have many ratings.

Notes: Enables average rating calculations.

4.8 User ↔ Rating (Future)
Type: One‑to‑Many

Meaning: A user can rate many recipes.

Notes: Prevents anonymous ratings.

5. Cardinality Summary
   Relationship	             Type	                   Notes
   User          →           Recipe	        1:M A user can create many recipes
   Recipe        →         Ingredient	    1:M	Ingredients belong to a recipe
   Recipe        →           Media	        1:M	Media files belong to a recipe
   Recipe        ↔          Category	    M:M	Future feature
   Recipe        →          Comment 	    1:M	Future feature
   User          →          Comment	        1:M	Future feature
   Recipe        →           Rating	        1:M	Future feature 
   User          →           Rating	        1:M	Future feature


This table merges the original relationship list with the expanded version.


6. Implementation Notes
   We will use JPA/Hibernate annotations (@OneToMany, @ManyToOne, @ManyToMany, @JoinTable).

Many‑to‑many relationships (e.g., Recipe–Category) require a join table.

We may start with unidirectional relationships for simplicity.

Cascade rules will be applied carefully to avoid unintended deletions.

Lazy loading will be used for collections to improve performance.



7. Future Considerations
   As Whats_Cookin evolves, we may introduce:

Soft deletes (archiving recipes instead of deleting)

Recipe versioning

Additional media types

User‑to‑user relationships (followers, friends)

Tagging system for flexible filtering

These will be added to the ERD as needed.