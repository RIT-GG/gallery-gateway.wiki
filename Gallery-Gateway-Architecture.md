# Backend
The backend is organized by functionality/responsibility. All database code is in 1 directory, all GraphQL is 1 directory (furthermore, all mutations, queries, and types have their own directories).

An *object* is anything stored in the database or accessible via GraphQL. *E.g.: User, Entry, Show*
## /db
Contains migrations and seeds for local development. 
**Migrations create** all tables needed in the database for the app.
**Seeds fill** tables in the database with test data.
## /models
Handles creating, reading, and writing to the database.
Manages data structure with a schema for each object.
Each object should have its own file

## /resolvers
This directory handles all GraphQL functionality for the **backend**.
Each object should have its own, separate, mutation AND query files. These should align with files the `models` directory
### /resolvers/mutations
Mutations are used to create OR modify data in the database.
### /resolvers/queries
Queries are used to retrieve data from the database.
### /resolvers/types
Types define entry points to the **GraphQL API**.
HIGHLY suggest reading the snippet below for more info
https://graphql.org/learn/execution/#root-fields-resolvers
## routes
Routes define entry points to the **Express API**
These routes are used for authentication, uploading data (typically multimedia), and downloading data (typically multimedia)
## Schema.js
Defines the fields and their expected type for all objects.
Compiles schema and resolvers.
Creates the `apollo-server` for handling GraphQL. Assigns the `authType` and `username` fields to the GraphQL context for each request.

# Frontend (frontend/src)
The front end is organized by role and functionality/responsibility. All Student related functionality is in the Student directory, same for Judges and Admins. In each role, code is organized by functionality/responsibility. Notably, responsibility for managing the state and rendered content is split. All role-specific state management is located in the respective containers directory.

## /Admin
Contains all Admin-specific state, data, and UI management.
### /Admin/components
Components are used by pages to render specific content. Examples include rendering a NavBar, a Card for displaying data, displaying a Show, etc.
### /Admin/containers
Containers are responsible for connecting Redux state with each React component.
### /Admin/mutations
Mutations hold all available GraphQL mutations for admins. These define which fields are sent to the backend AND which fields to be sent back in the response.
### /Admin/pages
Pages are the page layouts for Admins. Think of it as anything that would be a new URL would have a layout in the `pages` directory. *Pages are comprised of components*
### /Admin/queries
Queries hold all available GraphQL queries for admins. These define which fields should be returned in the response.