# Rust Web Development

* Part 1 Introduction to Rust: 1-2
* Part 2 Getting started: 3-8
* Part 3 Bring it into production: 9-11

# 1 Why Rust?
## 1.1 Batteries included: Rust's tooling
## 1.2 The Rust compiler
## 1.3 Rust for web services
## 1.4 Maintainability of Rust applications
# 2 Laying the foundation
## 2.1 Following the Rust playbook

> Modeling your resources with structs


> Understanding options


> Using documentation to solve errors


> Handling strings in Rust


> Taking an excursion into moving, borrowing, and ownership


> Using and implementing traits


> Handling results

## 2.2 Creating our web server

> Handling multiple requests at once


> Rust's asynchronous environment


> Rust's handling of async/await


> Using Rust's Future type


> Choosing a runtime


> Choosing a web framework

# 3 Create your first route handler
## 3.1 Getting to know our web framework: Warp

> What is included in Warp


> Warp's filter system

## 3.2 GET your first JSON response

> Align with your framework's way of thinking


> Handle the success route


> Get help from Serde


> Handle errors gracefully

## 3.3 Handling CORS headers

> Returning CORS headers on the application level


> Testing CORS responses

# 4 Implement a RESTful API
## 4.1 GET questions from in-memory

> Setting up a mock database


> Preparing a set of test data


> Reading from the fake database


> Parsing query parameters


> Returning custom errors

## 4.2 POST, PUT, and DELETE questions

> Updating our data in a thread-safe way


> Adding a question


> Updating a question


> Handling malformed requests


> Removing questions from the storage

## 4.3 POST answers via url-form-encoded

> Difference between url-form-encoded and JSON


> Adding answers via url-form-encoded

# 5 Clean up your codebase
## 5.1 Modularizing your code

> Using Rust's built-in mod system


> Practical folder structure for different use cases


> Creating libraries and sub-crates

## 5.2 Documenting your code

> Using doc comments and private comments


> Adding code in your comments

## 5.3 Linting and formatting your codebase

> Installing and using Clippy


> Formatting your code with Rustfmt

# 6 Logging, tracing, and debugging
## 6.1 Logging in your Rust application

> Implementing logging in your web service


> Logging incoming HTTP requests


> Creating structured logs

## 6.2 Tracing in asynchronous applications

> Introducing the Tracing crate


> Integrating tracing in our application

## 6.3 Debugging Rust applications

> Using GDB on the command line


> Debugging our web service with LLDB


> Using Visual Studio Code and LLDB

# 7 Add a database to your application
## 7.1 Setting up our example database
## 7.2 Creating our first tables
## 7.3 Working with a database crate

> Adding SQLx into our project


> Connecting Store to our database

## 7.4 Reimplementing our route handlers

> Adding the database to get_questions


> Reimplementing the add_question route handler


> Adjusting the update and delete questions handler


> Updating the add_answer route

## 7.5 Error handling and tracing database interactions
## 7.6 Integrating SQL migrations
## 7.7 Case study: Switching database management systems
# 8 Integrate third-party APIs
## 8.1 Preparing the codebase

> Picking an API


> Getting to know our HTTP crate


> Adding an example HTTP call with Reqwest


> Handling errors for external API requests

## 8.2 Deserializing JSON responses to structs

> Gathering API response information


> Creating types for our API responses

## 8.3 Sending questions and answers to the API

> Refactoring the add_question route handler


> Making profanity checks for updating questions


> Updating the add_answer route handler

## 8.4 Handling timeouts and multiple requests at once

> Implementing a retry for external HTTP calls


> Executing futures concurrently or in parallel

# 9 Add authentication and authorization
## 9.1 Adding authentication to our web service

> Creating the user concept


> Migrating the database


> Adding the registration endpoint


> Hashing the password


> Handling duplicate account errors


> Stateful vs. stateless authentication


> Adding the login endpoint


> Adding an expiry date to tokens

## 9.2 Adding authorization middleware

> Migrating the database tables


> Creating token validation middleware


> Extending existing routes to handle account IDs

## 9.3 What we didn't cover
# 10 Deploy your application
## 10.1 Setting up your application through environment variables

> Set up config files


> Accept command-line inputs for your application


> Read and parse environment variables into your web service

## 10.2 Compiling your web service for different environments

> Development vs. release flag when building your binary


> Cross-compile your binary for different environments

## 10.3 Using build.rs in your build process
## 10.4 Creating the right Docker image for your web service

> Create a statically linked Docker image


> Set up a local Docker environment with docker-compose


> Extract the configuration of the web server into a new module

# 11 Testing your Rust application
## 11.1 Unit testing our business logic

> Testing the pagination logic and dealing with custom errors


> Testing the Config module with environment variables


> Testing the profanity module with a newly created mock server

## 11.2 Testing our Warp filters
## 11.3 Creating an integration testing setup

> Splitting up the codebase into a lib.rs and a binary


> Creating the integration-test crate and the oneshot server implementation


> Adding the registration test


> Unwinding in case of an error


> Testing the login and posting questions


# 12 Appendix A: Thinking about security

## 12.1 A.1 Verify your dependencies for security issues

## 12.2 A.2 Verify your own code

## 12.3 A.3 Closing words
