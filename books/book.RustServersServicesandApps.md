# Rust Servers, Services, and Apps

* Part 1. Web servers and services: 1-6
* Part 2. Server-side web applications: 7-9
* Part 3. Advanced topic: Async Rust: 10-12

# 1 Why Rust for web applications?
## 1.1 Introducing modern web applications
## 1.2 Choosing Rust for web applications

> Characteristics of web applications


> Benefits of Rust for web applications


> What does Rust not have?

## 1.3 Visualizing the example application

> What will we build?


> Technical guidelines for the example application

# 2 Writing a basic web server from scratch
## 2.1 The networking model
## 2.2 Writing a TCP server in Rust

> Designing the TCP/IP communication flow


> Writing the TCP server and client

## 2.3 Writing an HTTP server in Rust

> Parsing HTTP request messages


> Constructing HTTP response messages


> Writing the main() function and server module


> Writing the router and handler modules


> Testing the web server

# 3 Building a RESTful web service
## 3.1 Getting started with Actix

> Writing the first REST API


> Understanding Actix concepts

## 3.2 Building web APIs with REST

> Defining the project scope and structure


> Defining and managing application state


> Defining the data model


> Posting a course


> Getting all the courses for a tutor


> Getting the details of a single course

# 4 Performing database operations
## 4.1 Setting up the project structure
## 4.2 Writing our first async connection to database (iteration 1)

> Selecting the database and connection library


> Setting up the database and connecting with an async pool

## 4.3 Setting up the web service and writing unit tests (iteration 2)

> Setting up the dependencies and routes


> Setting up the application state and data model


> Setting up the connection pool using dependency injection


> Writing the unit tests

## 4.4 Creating and querying records from the database (iteration 3)

> Writing database access functions


> Writing handler functions


> Writing the main() function for the database-backed web service

# 5 Handling errors
## 5.1 Setting up the project structure
## 5.2 Basic error handling in Rust and Actix Web
## 5.3 Defining a custom error handler
## 5.4 Error handling for retrieving all courses
## 5.5 Error handling for retrieving course details
## 5.6 Error handling for posting a new course
# 6 Evolving the APIs and fearless refactoring
## 6.1 Revamping the project structure
## 6.2 Enhancing the data model for course creation and management

> Making changes to the data model


> Making changes to the course APIs

## 6.3 Enabling tutor registration and management

> Data model and routes for tutors


> Handler functions for tutor routes


> Database access functions for tutor routes


> Database scripts for tutors


> Run and test the tutor APIs

# 7 Introducing server-side web apps in Rust
## 7.1 Introducing server-side rendering
## 7.2 Serving a static web page with Actix
## 7.3 Rendering a dynamic web page with Actix and Tera
## 7.4 Adding user input with forms
## 7.5 Displaying a list with templates
## 7.6 Writing and running client-side tests
## 7.7 Connecting to the backend web service
# 8 Working with templates for tutor registration
## 8.1 Writing the initial web application
## 8.2 Displaying the registration form
## 8.3 Handling registration submission
# 9 Working with forms for course maintenance
## 9.1 Designing user authentication
## 9.2 Setting up the project structure
## 9.3 Implementing user authentication
## 9.4 Routing HTTP requests
## 9.5 Creating a resource with the HTTP POST method
## 9.6 Updating a resource with the HTTP PUT method
## 9.7 Deleting a resource with the HTTP DELETE method
# 10 Understanding async Rust
## 10.1 Introducing async programming concepts
## 10.2 Writing concurrent programs
## 10.3 Diving deeper into async Rust
## 10.4 Understanding futures
## 10.5 Implementing a custom future
# 11 Building a P2P node with async Rust
## 11.1 Introducing peer-to-peer networks

> Transport


> Peer identity


> Security


> Peer routing


> Messaging


> Stream multiplexing

## 11.2 Understanding the core architecture of libp2p networking

> Peer IDs and key pairs


> Multiaddresses


> Swarm and network behavior

## 11.3 Exchanging ping commands between peer nodes
## 11.4 Discovering peers
# 12 Deploying web services with Docker
## 12.1 Introducing production deployment of servers and apps

> Software deployment cycle


> Docker container basics

## 12.2 Writing the Docker container

> Checking the Docker installation


> Writing a simple Docker container


> Multistage Docker build

## 12.3 Building the database container

> Packaging the Postgres database


> Creating database tables

## 12.4 Packaging the web service with Docker
## 12.5 Orchestrating Docker containers with Docker Compose

# Appendix A: Postgres installation
