### Project Architecture

## Overview

This application is divided into two solutions: the store API (server) and the web UI (client). The store API contains several sub-projects for accessing the database and managing business logic.

## StoreDB

This is a sub-project of the store API solution. It contains:
* The models used to represent data
* The **StoreContext** class, which provides a context for accessing the store database (extends [DbContext](https://docs.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.dbcontext?view=efcore-5.0))
* Several interfaces which segregate the methods for making CRUD operations to the database.
* The **DBRepo** class, which contains the implementation for making CRUD operations to the database.

## StoreLib

This is a sub-project of the store API solution. It contains the services which provide the business logic of the application.

## StoreTest

This is a sub-project of the store API solution. It used solely for running unit tests.

## StoreAPI

This is a sub-project of the store API solution. This project manages the actual web API interface. It contains controllers that receive HTTP requests and return the appropriate data result. Data that is requested is returned as a JSON object. This API is RESTful.

## StoreWebUI

This project manages the web UI client interface. It uses Asp.Net MVC to manage controllers, views, and models. It includes:
* Unique models for representing data to the web UI
* Controllers that receive HTTP requests and make the appropriate requests to the store API
* Views which provide the structure for the visual web interface that users will see
* The **StoreHttpClient** class, which manages a single static [HttpClient](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient?view=net-5.0) for the controllers to make HTTP requests through
* The **SessionExtensions** class, which allows the controllers to set, get, and remove session data with ease by adding extensions to the [ISession](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.isession) interface