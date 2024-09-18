# API Documentation

Welcome to the **DevRank API Documentation**. This page provides details on the RESTful API endpoints used by the platform, allowing interaction between the frontend and backend of the system. As the project evolves, more detailed information about each endpoint, including request and response formats, will be added.

**Note:** All listed endpoints are not yet implemented and are placeholders for future development.

## Table of Contents

- [Authentication](#authentication)
- [Developer Endpoints](#developer-endpoints)
- [Employer Endpoints](#employer-endpoints)
- [Evaluation and Badge System](#evaluation-and-badge-system)
- [Verification Endpoints](#verification-endpoints)
- [Search and Ranking](#search-and-ranking)
- [Error Codes](#error-codes)

---

## Authentication

The authentication system will use **OAuth2** for user login and authorization. Endpoints related to authentication will include:

- `POST /api/auth/register` - Register a new user. **(Not yet implemented)**
- `POST /api/auth/login` - User login with credentials. **(Not yet implemented)**
- `POST /api/auth/logout` - Log out the authenticated user. **(Not yet implemented)**
- `POST /api/auth/refresh-token` - Refresh the access token for an authenticated session. **(Not yet implemented)**

Detailed documentation for these endpoints will be added as they are implemented.

---

## Developer Endpoints

Endpoints related to developer actions, such as creating and updating profiles, submitting credentials, and viewing rankings:

- `GET /api/developers/{id}` - Get developer profile details. **(Not yet implemented)**
- `PUT /api/developers/{id}` - Update a developer's profile. **(Not yet implemented)**
- `POST /api/developers/{id}/verify` - Submit educational credentials or certifications for verification. **(Not yet implemented)**
- `GET /api/developers/{id}/rank` - Retrieve developer's current rank based on verified achievements. **(Not yet implemented)**

---

## Employer Endpoints

Endpoints allowing employers to search for developers, filter candidates, and manage hiring-related actions:

- `GET /api/developers` - Search for developers using filters (e.g., tech stack, salary, location). **(Not yet implemented)**
- `POST /api/employers/{id}/save-search` - Save a search query for future use. **(Not yet implemented)**
- `POST /api/employers/{id}/contact/{developerId}` - Contact a developer for a potential job opportunity. **(Not yet implemented)**

---

## Evaluation and Badge System

Endpoints related to developer evaluations, badges earned, and their integration into the ranking system:

- `GET /api/evaluations` - Retrieve a list of available evaluations for developers. **(Not yet implemented)**
- `GET /api/evaluations/{id}` - Retrieve the details of a specific evaluation. **(Not yet implemented)**
- `POST /api/evaluations/{id}/submit` - Submit answers for an evaluation. **(Not yet implemented)**
- `GET /api/developers/{id}/badges` - View badges earned by the developer. **(Not yet implemented)**

---

## Verification Endpoints

Endpoints for managing the verification of educational credentials and professional certifications:

- `POST /api/verification/degree` - Verify educational credentials (e.g., degrees). **(Not yet implemented)**
- `POST /api/verification/certification` - Verify professional certifications. **(Not yet implemented)**

---

## Search and Ranking

Endpoints for managing and retrieving developer rankings, with various filterable criteria for employers:

- `GET /api/developers/rankings` - Retrieve a list of developers ranked based on credentials, evaluations, and certifications. **(Not yet implemented)**
- `GET /api/developers/rankings?techStack=React&location=remote` - Search for developers by tech stack and location. **(Not yet implemented)**

---

## Error Codes

The API will return standard HTTP status codes to indicate the success or failure of requests. Here is a placeholder for some common error codes that will be used across the API:

- `400 Bad Request`: The request was invalid or malformed.
- `401 Unauthorized`: Authentication is required and has failed or has not been provided.
- `403 Forbidden`: The user does not have permission to access the requested resource.
- `404 Not Found`: The requested resource could not be found.
- `500 Internal Server Error`: The server encountered an unexpected condition that prevented it from fulfilling the request.

---

## Documentation Updates

This documentation will be updated as the project progresses and endpoints are implemented. Detailed information on how to interact with each endpoint, including examples of request and response bodies, will be provided in future updates.