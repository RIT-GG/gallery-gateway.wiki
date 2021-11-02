# Backend
Only listing directories the team will be interacting with.
An *object* is anything stored in the database or accessible via GraphQL. E.g.: User, Entry, Show
## /db
Contains migrations and seeds for local development. 
Migrations create all tables needed in the database for the app.
Seeds fill tables in the database with test data.
## /models
Handles creating, reading, and writing to the database.
Manages data structure with a schema for each object.
Each object should have its own file

## /resolvers
This directory handles all GraphQL functionality for the *backend*.
Each object should have its own, separate, mutation AND query files. These should align with files the `models` directory
### /resolvers/mutations
Mutations are used to create OR modify data in the database.
### /resolvers/queries
Queries are used to retrieve data from the database.
### /resolvers/types
Types define entry points to the *GraphQL API*.
HIGHLY suggest reading the snippet below for more info
https://graphql.org/learn/execution/#root-fields-resolvers
## routes
Routes define entry points to the *Express API*
These routes are used for authentication, uploading data (typically multimedia), and downloading data (typically multimedia)
## Schema.js
Defines the fields and their expected type for all objects.
Compiles schema and resolvers
Creates the `apollo-server` for handling GraphQL
Assigns the `authType` and `username` fields to the GraphQL context for each request
# Frontend