# NotesAPI

Backend 2.0 Final Assignment — NOVI Hogeschool

## Table of Contents

1. Introduction and Functionality
2. Requirements
3. Technologies and Project Structure
4. Local Installation
5. Authentication and User Roles
6. Running and Testing
7. Sample Data
8. API Usage and Documentation
9. Troubleshooting
10. AI Assistance

---

## 1. Introduction and Functionality

NotesAPI is a REST backend application developed using Java and Spring Boot as part of my Backend Development final assignment at NOVI Hogeschool.

The purpose of this application is to allow users to manage and organise their notes. Users can create, view, update and delete notes. They can also organise their notes using categories and tags, create reminders and upload attachments.

The main functionalities are:

- Create, view, update and delete notes.
- Organise notes using categories.
- Add tags to notes.
- Create and manage reminders.
- Upload, download and delete attachments.
- Manage user records.
- Secure endpoints using Keycloak authentication and role-based authorisation.

The application communicates with a PostgreSQL database to store information. It returns JSON responses for normal API requests and file data for attachment downloads.

This project focuses on backend development and does not include a frontend application.

## 2. Requirements

The following software is needed to run NotesAPI locally:

- Java 21 (LTS)
- Apache Maven
- PostgreSQL
- Keycloak
- Postman or another REST API testing tool
- Git

A PostgreSQL database named `notesapi` and a Keycloak realm named `notesapi` are required.

## 3. Technologies and Project Structure

### Technologies Used

**Java 21:** The main programming language used to develop the application.

**Spring Boot:** Used to create the REST API and manage application configuration.

**Spring Web:** Handles HTTP requests and responses.

**Spring Data JPA and Hibernate:** Used to communicate with the relational database.

**PostgreSQL:** Stores users, notes, categories, tags, reminders and attachment information.

**Spring Security:** Protects API endpoints.

**Keycloak:** Handles authentication and user roles using OAuth2 and JWT tokens.

**Maven:** Manages dependencies and builds the application.

**JUnit and Mockito:** Used for automated unit testing.

**Spring Boot Test and MockMvc:** Used to test application behaviour and HTTP endpoints.

**H2:** Used as a test database for integration testing.

### Project Structure

The main repository contains a nested Maven project.

```text
notesapi/
│
├── README.md
│
└── notesapi/
    │
    ├── pom.xml
    │
    └── src/
        │
        ├── main/
        │   ├── java/com/farwa/notesapi/
        │   │   ├── config/
        │   │   ├── controller/
        │   │   ├── dto/
        │   │   ├── model/
        │   │   ├── repository/
        │   │   └── service/
        │   │
        │   └── resources/
        │       ├── application.properties
        │       └── data.sql
        │
        └── test/
```

**config:** Contains the Spring Security configuration.

**controller:** Contains REST controllers that receive HTTP requests.

**dto:** Contains request and response objects used to transfer data.

**model:** Contains JPA entities representing database tables.

**repository:** Provides database access using Spring Data JPA.

**service:** Contains business logic and validation rules.

**resources:** Contains application configuration and sample SQL data.

**test:** Contains automated unit and integration tests.

## 4. Local Installation

### Step 1: Clone the Repository

Clone the project from GitHub:

```bash
git clone https://github.com/farwara/notesapi.git
```

Open the project folder:

```bash
cd notesapi/notesapi
```

This is the Maven project directory containing `pom.xml`.

### Step 2: Configure PostgreSQL

Install PostgreSQL and make sure the database server is running.

Create a database named:

```sql
CREATE DATABASE notesapi;
```

Configure the PostgreSQL connection in:

`src/main/resources/application.properties`

Example configuration:

```properties
spring.application.name=notesapi

spring.datasource.url=jdbc:postgresql://localhost:5432/notesapi
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

Set the `DB_PASSWORD` environment variable to the password of your local PostgreSQL user.

The database username, password and port can be adjusted depending on the local PostgreSQL installation.

### Step 3: Configure Keycloak

Install and start Keycloak.

Import the provided Keycloak realm configuration JSON file.

The application uses a realm named:

`notesapi`

The expected Keycloak issuer URL is:

`http://localhost:8081/realms/notesapi`

Add the following configuration to `application.properties`:

```properties
spring.security.oauth2.resourceserver.jwt.issuer-uri=http://localhost:8081/realms/notesapi
```

Make sure Keycloak is running on port 8081, or update the issuer URL if a different port is used.

Create or verify users with the appropriate realm roles:

- ADMIN
- USER
- VIEWER

These roles must be included in the JWT token under `realm_access.roles`.

### Step 4: Configure Sample Data

The project includes a `data.sql` file containing example categories and tags.

To initialise the database using this file, include these properties:

```properties
spring.sql.init.mode=always
spring.jpa.defer-datasource-initialization=true
```

The SQL file will run when the application starts.

### Step 5: Start the Application

Make sure PostgreSQL and Keycloak are running.

Open a terminal in the Maven project directory and run:

```bash
mvn spring-boot:run
```

The application normally starts at:

`http://localhost:8080`

The port may differ if it has been changed in the configuration.

### Step 6: Test the API Using Postman

Open Postman and create an HTTP request.

For example:

```http
GET http://localhost:8080/api/notes
```

Add an access token obtained from Keycloak:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

For JSON requests, add:

```http
Content-Type: application/json
```

Send the request to test the endpoint.

A valid JWT token with the required role is necessary to access protected endpoints.

## 5. Authentication and User Roles

NotesAPI uses Spring Security and Keycloak for authentication and authorisation.

Keycloak generates JWT access tokens. Spring Security validates these tokens and checks the user's roles before allowing access to API endpoints.

The application uses stateless authentication, meaning it does not maintain server-side login sessions.

### User Roles

There are three roles in the application.

**ADMIN**

An administrator can create user records and perform read, create, update and delete operations on notes, categories, tags, reminders and attachments.

**USER**

A regular user can read, create, update and delete notes, categories, tags, reminders and attachments, subject to any additional ownership checks in the service layer.

**VIEWER**

A viewer has read-only access to notes, categories, tags, reminders and attachment information. A viewer can also download attachments.

### Authorisation Overview

| Functionality | ADMIN | USER | VIEWER |
|---|---|---|---|
| Create user | Yes | No | No |
| View notes | Yes | Yes | Yes |
| Create notes | Yes | Yes | No |
| Update notes | Yes | Yes | No |
| Delete notes | Yes | Yes | No |
| View categories and tags | Yes | Yes | Yes |
| Manage categories and tags | Yes | Yes | No |
| View reminders | Yes | Yes | Yes |
| Manage reminders | Yes | Yes | No |
| Download attachments | Yes | Yes | Yes |
| Upload/delete attachments | Yes | Yes | No |

The application also applies service-level checks where implemented. These may further restrict access to individual records.

## 6. Running and Testing

### Running the Application

From the Maven project directory:

```bash
mvn spring-boot:run
```

### Running Automated Tests

To run all tests:

```bash
mvn clean test
```

The project contains several types of tests.

**Unit Tests**

JUnit and Mockito are used to test service methods independently.

The tested services include:

- NoteService
- CategoryService

**Controller Tests**

MockMvc is used to test HTTP requests and controller behaviour.

**Integration Tests**

Spring Boot integration tests are used to check how application components work together.

H2 is used as a test database for database-related integration tests.

The test results can be viewed in the terminal or through Maven test reports.

## 7. Sample Data

The application contains a `data.sql` file in:

`src/main/resources/data.sql`

This file inserts example categories and tags into the database.

### Sample Categories

- Work
- Personal
- Study

### Sample Tags

- Important
- Urgent
- Ideas

The SQL statements use PostgreSQL's `ON CONFLICT (name) DO NOTHING` to avoid creating duplicate records when the application restarts.

The current sample file initialises categories and tags. It does not automatically create users, notes, reminders or attachments.

## 8. API Usage and Documentation

The default API base URL is:

`http://localhost:8080`

NotesAPI provides 25 REST endpoints.

### Available Resources

**Users**

`POST /api/users`

**Notes**

`GET /api/notes`

`GET /api/notes/{id}`

`POST /api/notes`

`PUT /api/notes/{id}`

`DELETE /api/notes/{id}`

**Categories**

`GET /api/categories`

`GET /api/categories/{id}`

`POST /api/categories`

`PUT /api/categories/{id}`

`DELETE /api/categories/{id}`

**Tags**

`GET /api/tags`

`GET /api/tags/{id}`

`POST /api/tags`

`PUT /api/tags/{id}`

`DELETE /api/tags/{id}`

**Reminders**

`GET /api/reminders`

`GET /api/reminders/{id}`

`POST /api/reminders`

`PUT /api/reminders/{id}`

`DELETE /api/reminders/{id}`

**Attachments**

`POST /api/attachments/{noteId}`

`GET /api/attachments/{id}`

`GET /api/attachments/{id}/download`

`DELETE /api/attachments/{id}`

### Example: Create a Category

**Request**

```http
POST /api/categories
Content-Type: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
```

**Request Body**

```json
{
  "name": "Work"
}
```

**Example Response**

```json
{
  "id": 1,
  "name": "Work"
}
```

The actual ID depends on the database.

### Example: Create a Note

**Request**

```http
POST /api/notes
Content-Type: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
```

**Request Body**

```json
{
  "title": "Study Spring Boot",
  "content": "Practise creating REST endpoints",
  "categoryId": 1,
  "tagIds": [1, 2]
}
```

The category and tag IDs must refer to existing database records.

### API Documentation

The complete endpoint documentation is provided separately in:

`NotesAPI_API_Documentation.pdf`

This document describes the HTTP methods, request and response examples, input fields and role-based permissions.

A Postman collection JSON file and a Keycloak realm export JSON file are provided separately for testing and configuration.

## 9. Troubleshooting

### Database Connection Error

If the application cannot connect to PostgreSQL:

- Check whether PostgreSQL is running.
- Verify that the `notesapi` database exists.
- Check the database username and password.
- Verify the configured database port.

### 401 Unauthorized

This normally means the request does not contain a valid access token.

Check that the token has not expired and that the Keycloak issuer configuration is correct.

### 403 Forbidden

This normally means the authenticated user does not have permission to access the requested endpoint or record.

Check the assigned Keycloak realm roles and any service-level ownership rules.

### Sample Data Not Appearing

Check whether the SQL initialisation properties are configured correctly.

Also check the application startup logs for SQL errors.

### Port Already in Use

Check whether another application is using port 8080 or 8081.

### Attachment Upload Errors

Check the configured upload directory and file permissions.

## 10. AI Assistance

ChatGPT was used as a supporting tool during the project for understanding technical concepts, debugging, test ideas and documentation drafting.

The application code, tests and documentation should be checked against the final working implementation before submission.

The details of AI assistance and relevant prompts are documented in the assignment appendix.