
# NotesAPI

Backend 2.0 Final Assignment — NOVI Hogeschool  
Student: Farwa Rafique  
Repository: https://github.com/farwara/notesapi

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

NotesAPI is a REST backend application developed using Java and Spring Boot as part of my Backend 2.0 final assignment at NOVI Hogeschool.

The purpose of this application is to allow users to manage and organise their personal notes. Users can create, view, update and delete notes, organise them using categories and tags, create reminders and upload attachments.

The main functionalities are:

- Create, view, update and delete notes.
- Organise notes using categories.
- Assign multiple tags to notes.
- Create and manage reminders.
- Upload, download and delete attachments.
- Create local user records.
- Secure endpoints using Keycloak authentication.
- Apply role-based authorisation.
- Restrict access to personal notes through ownership checks.
- Validate incoming requests using DTOs.
- Store information in a relational PostgreSQL database.

The application returns JSON responses for standard API requests and file data for attachment downloads.

This project focuses on backend development and does not include a frontend application.

---

## 2. Requirements

The following software is required to run NotesAPI locally:

- Java 21 (LTS)
- Apache Maven or the included Maven Wrapper
- PostgreSQL
- Keycloak
- Postman 
- Git, when cloning the repository
- pgAdmin 

Official software websites:

- Java: https://www.oracle.com/java/
- Maven: https://maven.apache.org/
- PostgreSQL: https://www.postgresql.org/
- Keycloak: https://www.keycloak.org/
- Postman: https://www.postman.com/
- Git: https://git-scm.com/

The application uses the following local configuration:

| Component | Configuration |
|---|---|
| Java | 21 LTS |
| Spring Boot | 4.1.1 |
| Application port | 8080 |
| PostgreSQL port | 5432 |
| Database name | notesapi |
| Keycloak port | 8081 |
| Keycloak realm | notesapi |
| Keycloak client | notesapi-client |

---

## 3. Technologies and Project Structure

### Technologies Used

**Java 21:** The main programming language used to develop the application.

**Spring Boot:** Used to create the REST API and manage application configuration.

**Spring Web:** Handles HTTP requests and responses.

**Spring Data JPA and Hibernate:** Used to communicate with the relational database and manage entity relationships.

**PostgreSQL:** Stores users, notes, categories, tags, reminders and attachment information.

**Spring Security:** Protects API endpoints and controls access based on roles.

**Keycloak:** Handles authentication and provides JWT access tokens.

**OAuth2 Resource Server:** Validates JWT access tokens received by the application.

**Jakarta Validation:** Validates incoming request DTOs.

**Maven:** Manages dependencies and builds the application.

**JUnit and Mockito:** Used for automated unit testing.

**Spring Boot Test and MockMvc:** Used to test application behaviour and HTTP endpoints.

**H2:** Used as an in-memory database for database-related integration tests.

### Project Structure

The main GitHub repository contains a nested Maven project.

```text
notesapi/
└── notesapi/
    ├── README.md
    ├── pom.xml
    ├── .mvn/
    ├── mvnw
    ├── mvnw.cmd
    └── src/
        ├── main/
        │   ├── java/com/farwa/notesapi/
        │   │   ├── config/
        │   │   ├── controller/
        │   │   ├── dto/
        │   │   ├── exception/
        │   │   ├── model/
        │   │   ├── repository/
        │   │   └── service/
        │   └── resources/
        │       ├── application.properties
        │       └── data.sql
        └── test/
```

**config:** Contains the Spring Security configuration.

**controller:** Contains REST controllers that receive HTTP requests.

**dto:** Contains request and response objects used to transfer and validate data.

**exception:** Contains custom exceptions and centralised exception handling.

**model:** Contains JPA entities representing database tables.

**repository:** Provides database access using Spring Data JPA.

**service:** Contains business logic, validation and ownership checks.

**resources:** Contains application configuration and sample SQL data.

**test:** Contains automated unit and integration tests.

### Application Architecture

The application follows a layered architecture:

```text
Client / Postman
       |
Spring Security / JWT Validation
       |
   Controller
       |
     Service
       |
   Repository
       |
   PostgreSQL
```

The controller receives requests, the service processes business logic and the repository communicates with the database.

Keycloak is responsible for issuing access tokens.

---

## 4. Local Installation

### Step 1: Obtain the Project

Clone the project from GitHub:

```bash
git clone https://github.com/farwara/notesapi
```

Open the Maven project directory:

```bash
cd notesapi/notesapi
```

Alternatively, extract the submitted ZIP file and navigate to the folder containing `pom.xml`.

All Maven commands must be executed from this directory.

Verify the Java and Maven installations:

```bash
java -version
mvn -version
```

Java 21 should be installed and selected.

### Step 2: Configure PostgreSQL

Install PostgreSQL and make sure the database server is running.

Open pgAdmin 

Create a database named `notesapi`:

```sql
CREATE DATABASE notesapi;
```

The database can also be created using the pgAdmin graphical interface.

Open the following configuration file:

```text
src/main/resources/application.properties
```

Configure the database connection and Keycloak issuer using the following local development configuration:

```properties
spring.application.name=notesapi

# PostgreSQL database connection
spring.datasource.url=jdbc:postgresql://localhost:5432/notesapi
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}

# JPA / Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# Keycloak JWT configuration
spring.security.oauth2.resourceserver.jwt.issuer-uri=http://localhost:8081/realms/notesapi

# Sample data
spring.sql.init.mode=always
spring.jpa.defer-datasource-initialization=true

# Multipart file configuration
spring.servlet.multipart.max-file-size=5MB
spring.servlet.multipart.max-request-size=6MB
```

The database username and port can be adjusted depending on the local PostgreSQL installation.

Set the `DB_PASSWORD` environment variable to the password of the local PostgreSQL user.

For Windows PowerShell:

```powershell
$env:DB_PASSWORD = "YOUR_LOCAL_DATABASE_PASSWORD"
```

For Linux or macOS:

```bash
export DB_PASSWORD="YOUR_LOCAL_DATABASE_PASSWORD"
```

The environment variable must be available in the terminal or environment used to start the application.

Replace the placeholder with the actual local database password. Do not commit real passwords to the public GitHub repository.

Hibernate creates or updates the required database tables when the application starts.

### Step 3: Install and Configure Keycloak

Download and extract Keycloak from:

https://www.keycloak.org/downloads

Open a terminal in the extracted Keycloak directory.

For Windows:

```powershell
.\bin\kc.bat start-dev --http-port=8081
```

For Linux or macOS:

```bash
./bin/kc.sh start-dev --http-port=8081
```

Complete the initial administrator setup required by the installed Keycloak version.

Open the Keycloak Admin Console:

```text
http://localhost:8081/admin
```

Log in using the Keycloak administrator account.

The development mode is intended for local testing and is not a production deployment configuration.

### Import the Keycloak Realm

The Keycloak configuration is provided separately in:

```text
realm-export.json
```

To import the realm:

1. Open the Keycloak Admin Console.
2. Open the realm selection menu.
3. Select Create realm.
4. Select the provided `realm-export.json` file.
5. Import the configuration.
6. Verify that the `notesapi` realm exists.

The application uses the following Keycloak configuration:

| Setting | Value |
|---|---|
| Realm | notesapi |
| Client ID | notesapi-client |
| Client protocol | OpenID Connect |
| Client authentication | Off (public client) |
| Direct Access Grants | Enabled |
| Issuer URL | http://localhost:8081/realms/notesapi |

Verify these settings under Clients in the Keycloak Admin Console.

The following realm roles must exist:

- ADMIN
- USER
- VIEWER

The roles must be included in the JWT under `realm_access.roles`.

### Create Keycloak Test Users

The realm export provides the realm and client configuration. Test users can be created manually if they are not included.

To create a test user:

1. Select the `notesapi` realm.
2. Open Users.
3. Select Add user.
4. Enter a username and email address.
5. Enable the user and save the record.
6. Open Credentials.
7. Set a test password.
8. Disable Temporary for the test password.
9. Open Role mapping.
10. Assign the appropriate realm role.

Create separate test accounts to verify each authorisation level.

Example test accounts:

| Username | Email | Realm role |
|---|---|---|
| admin-test | admin-test@example.com | ADMIN |
| user-test | user-test@example.com | USER |
| viewer-test | viewer-test@example.com | VIEWER |

These are example accounts to be created during local installation.

Use local test passwords and do not publish personal credentials.

### Step 4: Configure Sample Data

The project includes a `data.sql` file containing example categories and tags.

The file is located at:

```text
src/main/resources/data.sql
```

To initialise the database using this file, verify that the following properties are configured:

```properties
spring.sql.init.mode=always
spring.jpa.defer-datasource-initialization=true
```

These properties allow the SQL file to execute after Hibernate has prepared the database tables.

The SQL file uses PostgreSQL's `ON CONFLICT` functionality to prevent duplicate category and tag names.

### Step 5: Start the Application

Make sure PostgreSQL and Keycloak are running.

Open a terminal in the Maven project directory containing `pom.xml`.

Set the database password environment variable if it has not already been configured.

Start the application:

```bash
mvn spring-boot:run
```

Alternatively, use the Maven Wrapper.

For Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

For Linux or macOS:

```bash
./mvnw spring-boot:run
```

The application normally starts at:

```text
http://localhost:8080
```

Check the terminal for successful application startup and database connection messages.

### Step 6: Link Keycloak Users to PostgreSQL

NotesAPI uses the subject claim (`sub`) from the Keycloak JWT to identify the corresponding local AppUser record in PostgreSQL.

Creating a user in Keycloak does not automatically create or link a local AppUser record.

The current implementation of the user creation endpoint does not automatically populate the `keycloakId` field.

After starting the Spring Boot application and creating the database tables:

1. Open the Keycloak Admin Console.
2. Select the `notesapi` realm.
3. Open Users.
4. Select the required test user.
5. Copy the user's ID.
6. Open pgAdmin.
7. Connect to the `notesapi` database.
8. Open the Query Tool.

Create a local database user using the following SQL example:

```sql
INSERT INTO app_user (username, email, keycloak_id)
VALUES (
    'user-test',
    'user-test@example.com',
    'YOUR_KEYCLOAK_USER_ID'
);
```

Replace `YOUR_KEYCLOAK_USER_ID` with the actual user ID copied from Keycloak.

If the local user already exists, update the existing record instead:

```sql
UPDATE app_user
SET keycloak_id = 'YOUR_KEYCLOAK_USER_ID'
WHERE username = 'user-test';
```

Verify the database records:

```sql
SELECT id, username, email, keycloak_id
FROM app_user;
```

Repeat this procedure for the required test accounts.

The `keycloak_id` value must match the subject claim (`sub`) in the corresponding Keycloak JWT.

Usernames, email addresses and Keycloak IDs must respect the database uniqueness constraints.

This connection is required when the application needs to identify the local user, for example when creating a note.

### Step 7: Obtain a JWT Access Token

Open Postman and create a new POST request.

Use the following URL:

```text
http://localhost:8081/realms/notesapi/protocol/openid-connect/token
```

In Postman, select:

```text
Body > x-www-form-urlencoded
```

Enter the following values:

| Key | Value |
|---|---|
| grant_type | password |
| client_id | notesapi-client |
| username | Your Keycloak test username |
| password | Your Keycloak test password |

Send the request.

A successful response contains an `access_token` and other token information.

Copy the access token.

For protected API requests, open the Authorization tab in Postman and select Bearer Token.

Paste the access token into the token field.

Alternatively, include the following HTTP header:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

For JSON requests, also include:

```http
Content-Type: application/json
```

Access tokens expire. Request a new token when necessary.

The password grant is used for local educational testing in this project. A production application should use a more appropriate authentication flow, such as Authorization Code with PKCE.

### Step 8: Import the Postman Collection

The Postman collection is provided separately as a JSON file.

To import it:

1. Open Postman.
2. Select Import.
3. Select the provided Postman collection JSON file.
4. Open the imported collection.
5. Verify the request URLs and HTTP methods.
6. Obtain a valid Keycloak access token.
7. Configure the Bearer Token for protected requests.
8. Replace example resource IDs with existing database IDs.

For example, send:

```http
GET http://localhost:8080/api/categories
Authorization: Bearer YOUR_ACCESS_TOKEN
```

A successful request returns the available categories.

---

## 5. Authentication and User Roles

NotesAPI uses Spring Security and Keycloak for authentication and authorisation.

Keycloak generates JWT access tokens. Spring Security validates these tokens and checks the user's roles before allowing access to protected endpoints.

The application uses stateless authentication, meaning it does not maintain server-side login sessions.

### ADMIN

An administrator can:

- Create local user records.
- View and manage all notes.
- Manage categories and tags.
- Manage reminders.
- Upload, view, download and delete attachments.

The administrator is exempt from the note ownership restrictions implemented in the service layer.

### USER

A regular user can:

- Create personal notes.
- View, update and delete their own notes.
- Manage shared categories and tags.
- Manage reminders associated with accessible notes.
- Upload, view, download and delete attachments associated with accessible notes.

A regular user cannot access the administrator-only user creation endpoint.

### VIEWER

A viewer has read-only access.

A viewer can:

- View accessible notes.
- View categories and tags.
- View accessible reminders.
- View attachment metadata.
- Download accessible attachments.

A viewer cannot create, update or delete resources.

### Authorisation Overview

| Functionality | ADMIN | USER | VIEWER |
|---|---|---|---|
| Create user | Yes | No | No |
| View notes | Yes | Own | Own |
| Create notes | Yes | Yes | No |
| Update notes | Yes | Own | No |
| Delete notes | Yes | Own | No |
| View categories and tags | Yes | Yes | Yes |
| Manage categories and tags | Yes | Yes | No |
| View reminders | Yes | Own | Own |
| Manage reminders | Yes | Own | No |
| View attachment metadata | Yes | Own | Own |
| Download attachments | Yes | Own | Own |
| Upload/delete attachments | Yes | Own | No |

Ownership restrictions are based on the associated note.

Categories and tags are shared resources and do not use the same individual ownership model.

### Ownership Validation

The application uses the JWT subject to identify the authenticated user.

The service layer checks whether the authenticated user owns the requested note.

This prevents regular users from accessing or modifying notes belonging to other users.

The associated reminder and attachment services also apply note ownership checks.

---

## 6. Running and Testing

### Running the Application

From the Maven project directory:

```bash
mvn spring-boot:run
```

### Building the Application

To build the application:

```bash
mvn clean package
```

The generated application files are placed in the `target` directory.

### Running Automated Tests

To execute the automated tests:

```bash
mvn clean test
```

To execute the Maven verification lifecycle:

```bash
mvn clean verify
```

Check the terminal output for test results and `BUILD SUCCESS`.

### Unit Tests

JUnit and Mockito are used to test service methods independently.

The tested services include:

- NoteService
- CategoryService

The tests cover successful operations and relevant error scenarios.

### Controller Tests

MockMvc is used to test HTTP requests and controller behaviour.

Controller tests verify API behaviour, request validation and relevant authorisation scenarios.

### Integration Tests

Spring Boot integration tests are used to check how application components work together.

H2 is used as an in-memory database for database-related integration tests.

The test-specific configuration is located in:

```text
src/test/resources/application-test.properties
```

### Test Results

During my project verification, I reported the following results:

- Maven BUILD SUCCESS.
- 100% line coverage for NoteService.
- 100% line coverage for CategoryService.
- Successful execution of unit and integration tests.

The reported coverage was measured in the development environment. Running Maven tests alone does not necessarily generate a coverage report.

Additional test evidence and reflections are provided in the separate Verantwoordingsdocument.

### Manual API Testing

Postman can be used to verify:

- Successful CRUD operations.
- Request DTO validation.
- Missing or invalid JWT access tokens.
- Role-based authorisation.
- Note ownership restrictions.
- Attachment upload and download.
- Resource-not-found scenarios.

---

## 7. Sample Data

The application contains a `data.sql` file in:

```text
src/main/resources/data.sql
```

### Sample Categories

- Work
- Personal
- Study

### Sample Tags

- Important
- Urgent
- Ideas

The SQL statements use PostgreSQL's `ON CONFLICT (name) DO NOTHING` to avoid creating duplicate records when the application restarts.

The sample data file does not automatically create users, notes, reminders or attachments.

Keycloak users and their corresponding local database records must be configured using the installation instructions.

Use the GET endpoints to retrieve the actual category and tag IDs before creating notes.

---

## 8. API Usage and Documentation

The default API base URL is:

```text
http://localhost:8080
```

NotesAPI provides 25 REST endpoints.

All implemented API endpoints require authentication and the appropriate authorisation level.

### Users

| Method | Endpoint | Allowed roles |
|---|---|---|
| POST | /api/users | ADMIN |

### Notes

| Method | Endpoint | Allowed roles |
|---|---|---|
| GET | /api/notes | ADMIN, USER, VIEWER |
| GET | /api/notes/{id} | ADMIN, USER, VIEWER |
| POST | /api/notes | ADMIN, USER |
| PUT | /api/notes/{id} | ADMIN, USER |
| DELETE | /api/notes/{id} | ADMIN, USER |

### Categories

| Method | Endpoint | Allowed roles |
|---|---|---|
| GET | /api/categories | ADMIN, USER, VIEWER |
| GET | /api/categories/{id} | ADMIN, USER, VIEWER |
| POST | /api/categories | ADMIN, USER |
| PUT | /api/categories/{id} | ADMIN, USER |
| DELETE | /api/categories/{id} | ADMIN, USER |

### Tags

| Method | Endpoint | Allowed roles |
|---|---|---|
| GET | /api/tags | ADMIN, USER, VIEWER |
| GET | /api/tags/{id} | ADMIN, USER, VIEWER |
| POST | /api/tags | ADMIN, USER |
| PUT | /api/tags/{id} | ADMIN, USER |
| DELETE | /api/tags/{id} | ADMIN, USER |

### Reminders

| Method | Endpoint | Allowed roles |
|---|---|---|
| GET | /api/reminders | ADMIN, USER, VIEWER |
| GET | /api/reminders/{id} | ADMIN, USER, VIEWER |
| POST | /api/reminders | ADMIN, USER |
| PUT | /api/reminders/{id} | ADMIN, USER |
| DELETE | /api/reminders/{id} | ADMIN, USER |

### Attachments

| Method | Endpoint | Allowed roles |
|---|---|---|
| POST | /api/attachments/{noteId} | ADMIN, USER |
| GET | /api/attachments/{id} | ADMIN, USER, VIEWER |
| GET | /api/attachments/{id}/download | ADMIN, USER, VIEWER |
| DELETE | /api/attachments/{id} | ADMIN, USER |

The `{id}` parameter represents the ID of the requested resource.

For attachment uploads, `{noteId}` represents the ID of the associated note.

Additional ownership restrictions apply where implemented.

### Example 1: Create a Category

Request:

```http
POST /api/categories
Content-Type: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Request body:

```json
{
  "name": "Projects"
}
```

Example response:

```json
{
  "id": 4,
  "name": "Projects"
}
```

The actual ID depends on the database.

Category names must be unique.

### Example 2: Create a Note

Request:

```http
POST /api/notes
Content-Type: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Request body:

```json
{
  "title": "Study Spring Boot",
  "content": "Practise creating REST endpoints",
  "categoryId": 1,
  "tagIds": [1, 2]
}
```

The title must not be blank.

The category and tag IDs must refer to existing database records.

The current service implementation expects both `categoryId` and `tagIds` to be supplied.

The note owner is determined using the authenticated user's JWT. A user ID does not need to be supplied in the request body.

Example response:

```json
{
  "id": 1,
  "title": "Study Spring Boot",
  "content": "Practise creating REST endpoints",
  "categoryId": 1,
  "tagIds": [1, 2],
  "createdAt": "2026-11-27T12:00:00",
  "updatedAt": null
}
```

The ID and timestamps are illustrative examples.

### Example 3: Create a Reminder

Request:

```http
POST /api/reminders
Content-Type: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Request body:

```json
{
  "date": "2026-12-01",
  "time": "09:00:00",
  "noteId": 1
}
```

The associated note must exist and must be accessible to the authenticated user.

The current implementation supports a maximum of one reminder per note.

Reminders store reminder information but do not automatically send email or push notifications.

### Example 4: Upload an Attachment

Request:

```http
POST /api/attachments/1
Authorization: Bearer YOUR_ACCESS_TOKEN
```

In Postman:

1. Select Body.
2. Select form-data.
3. Enter `file` as the key.
4. Change the key type from Text to File.
5. Select a supported file.
6. Send the request.

The number `1` represents an existing note ID.

Supported file types:

- PDF
- JPEG
- PNG

Maximum file size: 5 MB.

Empty files are not allowed.

The current implementation supports a maximum of one attachment per note.

Uploaded files are stored in the local `uploads` directory relative to the application's working directory.

The application stores attachment metadata in PostgreSQL and uses generated filenames and path validation to manage files.

### Example 5: Download an Attachment

Request:

```http
GET /api/attachments/1/download
Authorization: Bearer YOUR_ACCESS_TOKEN
```

The number `1` represents an existing attachment ID.

The endpoint returns the file contents rather than a standard JSON response.

### HTTP Status Codes

| Status | Meaning |
|---|---|
| 200 OK | Successful request |
| 400 Bad Request | Invalid input or validation error |
| 401 Unauthorized | Missing, invalid or expired access token |
| 403 Forbidden | Insufficient permissions or failed ownership check |
| 404 Not Found | Requested resource does not exist |
| 500 Internal Server Error | Unexpected application error |

The exact error response depends on the request and exception.

### API Documentation

The complete API documentation is provided separately in:

```text
NotesAPI_API_documentatie_NL.pdf
```

This document describes the available endpoints, HTTP methods, request and response examples, validation rules and role-based permissions.

The following files are also provided separately:

- NotesAPI.postman_collection.json
- realm-export.json

The Postman collection can be used to prepare and execute API requests.

The Keycloak realm export can be used to configure authentication and authorisation.

---

## 9. Troubleshooting

### Database Connection Error

If the application cannot connect to PostgreSQL:

- Check whether PostgreSQL is running.
- Verify that the `notesapi` database exists.
- Check the database username and password.
- Verify the configured database port.
- Check that the `DB_PASSWORD` environment variable is available.

### Application Fails to Start

- Verify that Java 21 is installed.
- Check the Maven configuration.
- Verify the database connection.
- Check the Keycloak issuer configuration.
- Review the error messages in the application terminal.

### Keycloak Connection Error

- Check whether Keycloak is running.
- Verify that Keycloak is using port 8081.
- Verify that the `notesapi` realm exists.
- Check the issuer URI in `application.properties`.

The configured issuer URI must match the issuer used in the JWT.

### Unable to Obtain an Access Token

- Check the token endpoint URL.
- Verify the client ID.
- Verify that Direct Access Grants are enabled.
- Check the test user's username and password.
- Verify that the user is enabled.
- Check whether the user has unfinished required account actions.

### 401 Unauthorized

This normally means the request does not contain a valid access token.

- Check the Bearer Token.
- Verify that the token has not expired.
- Check the Keycloak issuer configuration.
- Request a new access token if necessary.

### 403 Forbidden

This normally means the authenticated user does not have permission to access the requested endpoint or record.

- Check the assigned Keycloak realm roles.
- Verify that the token contains the required role.
- Check the note ownership restrictions.
- Verify that the local AppUser is correctly linked when required.

### Local User Not Found

If creating a note fails because the authenticated user cannot be linked to a local database account:

- Verify that the user exists in the `app_user` table.
- Check the `keycloak_id` value.
- Verify that it matches the JWT subject claim.
- Follow the user-linking instructions in Section 4.

### Sample Data Not Appearing

- Check the SQL initialisation properties.
- Verify that the application is connected to PostgreSQL.
- Check the application startup logs for SQL errors.
- Retrieve categories and tags using the GET endpoints.

### Resource Not Found

- Verify that the requested ID exists.
- Check that the category, tag or note ID used in the request is correct.
- Use the relevant GET endpoint to retrieve existing records.

### Duplicate Data Error

Usernames, email addresses, Keycloak IDs, category names and tag names are subject to database uniqueness constraints.

Use unique values when creating new records.

### Port Already in Use

Check whether another application is using port 8080 or 8081.

If a port is changed, update the application configuration and Postman request URLs accordingly.

### Attachment Upload Errors

- Verify that the file is not empty.
- Check that the file size does not exceed 5 MB.
- Verify that the file is PDF, JPEG or PNG.
- Check the `uploads` directory and file permissions.
- Verify that the associated note exists.
- Verify that the authenticated user has permission to access the note.
- Check whether the note already contains an attachment.
- Use `file` as the multipart form-data key.

### Automated Test Failure

- Verify that Java 21 is selected.
- Check the test-specific configuration.
- Run `mvn clean test`.
- Review the Maven test output and failure messages.

---

## 10. AI Assistance

ChatGPT (OpenAI) was used as a supporting tool during the development and documentation of this project.

AI assistance was used for:

- Understanding Java and Spring Boot concepts.
- Generating and improving code suggestions.
- Debugging application errors.
- Understanding database relationships.
- Spring Security and Keycloak configuration.
- Developing unit and integration test ideas.
- Reviewing and improving technical documentation.
- Preparing UML diagrams.
- Translating and improving written explanations.

The use of AI is documented in the Verantwoordingsdocument, including the relevant prompts in the AI appendix.

I remain responsible for understanding, reviewing, testing and explaining the submitted application and demonstrating the required learning outcomes.

---

## Project Repository

https://github.com/farwara/notesapi

Backend 2.0 Final Assignment, Version 4.2.
