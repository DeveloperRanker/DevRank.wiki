# Architecture

This document outlines the architecture of the **DevRank** platform. It provides an overview of the system's components, how they interact, and the technologies used to build the platform.

## Overview

DevRank is a web-based platform that allows developers to showcase their verified skills, certifications, and educational achievements, providing employers with a ranked list of active candidates. The system is built using a modern stack, leveraging **Spring Boot** for the backend, **React** for the frontend, and **PostgreSQL** as the database.

---

## System Architecture

### 1. **Frontend**

The frontend of DevRank is built using **React**, with the following key technologies:
- **React Router**: Used for routing and navigating between pages within the application.
- **Redux**: Used for state management to ensure a consistent state across components.
- **Axios**: Used to make HTTP requests from the frontend to the backend REST APIs.
  
The frontend communicates directly with the backend via **REST APIs** to retrieve and submit data. Users interact with the UI to:
- Create and manage their profiles.
- View their rank and badges.
- Search and filter developers (for employers).
  
### 2. **Backend**

The backend is built using **Java** and **Spring Boot**, and serves as the core of the platform. Key functionalities of the backend include:
- **RESTful API**: Exposes a set of APIs for the frontend to interact with the system, handling user authentication, developer profiles, verification processes, and rankings.
- **OAuth2**: Handles authentication and authorization using OAuth2. This allows developers and employers to log in securely, potentially using social logins or other external OAuth2 providers.
- **PostgreSQL**: The relational database used to store user profiles, verifications, rankings, evaluations, and other platform data.

The backend is designed following the **MVC pattern** (Model-View-Controller), separating concerns between data (models), API endpoints (controllers), and business logic (services).

---

## Data Flow

1. **User Actions**:
   - Users interact with the frontend, submitting or requesting data through the UI.
   
2. **HTTP Requests**:
   - The frontend makes HTTP requests (using Axios) to the backend REST APIs.
   
3. **Business Logic**:
   - The backend processes the request, applying business logic (e.g., calculating rankings, validating credentials).
   
4. **Database Interaction**:
   - The backend interacts with the **PostgreSQL** database to store or retrieve the necessary data.
   
5. **Response**:
   - The backend sends the response back to the frontend, which updates the UI accordingly.

---

## Key Components

### 1. **Frontend Components**
- **Authentication Module**: Handles user login, signup, and OAuth2-based authentication.
- **Profile Management**: Allows developers to create and update profiles, including educational credentials and certifications.
- **Ranking Display**: Provides a ranked list of developers based on verified skills and badges.
- **Employer Dashboard**: Offers search and filter functionality to help employers find developers.

### 2. **Backend Components**
- **REST API Layer**: Provides endpoints for user authentication, profile management, ranking, and employer search.
- **Business Logic Layer**: Encapsulates the core business logic, including ranking algorithms, verification processing, and badge management.
- **Data Access Layer**: Interacts with the PostgreSQL database for reading and writing data.

---

## Authentication & Authorization

DevRank implements **OAuth2** for secure authentication and authorization. This system allows developers and employers to sign in using third-party providers (such as Google, GitHub, etc.), or through the platform's own authentication mechanism. OAuth2 ensures that users' data is protected, and their credentials are never directly exposed to the platform.

- **OAuth2 Grant Type**: The platform will use the **Authorization Code Grant** type, ensuring secure, token-based access.

---

## Future Integrations

### **Payment Processing**
- DevRank plans to integrate a payment processing service to handle potential future features like premium job listings or premium developer accounts. Possible services include **Stripe** or **PayPal** for handling transactions.

### **Third-Party Verifications**
- Integration with external verification APIs to authenticate developers' educational qualifications and certifications.
- Planned integrations with certification platforms such as **HackerRank**, **Coursera**, and similar services.

---

## Deployment and Hosting

The platform will be deployed to a cloud provider (TBD). Possible deployment options include:
- **AWS**: Using services like **EC2**, **RDS**, or **Elastic Beanstalk** for hosting the application.
- **Heroku**: A potential option for easy deployment with minimal infrastructure management.
- **Google Cloud**: Offers similar services to AWS and is another option for cloud hosting.

The deployment process will include setting up environments for **development**, **staging**, and **production**, with a potential focus on scalability and performance optimization in the production environment.

---

## Continuous Integration / Continuous Deployment (CI/CD)

While the CI/CD tools and pipelines are not yet defined, the platform may incorporate:
- **GitHub Actions**: For automating tests, builds, and deployments.
- **Jenkins** or **CircleCI**: As alternatives for managing build pipelines, especially in larger-scale deployments.

---

## Database Schema

The **PostgreSQL** database is designed to store and manage the following key entities:
- **Users**: Developers, employers, and administrators.
- **Profiles**: Developer profiles including skills, credentials, and certifications.
- **Verifications**: Data related to degree and certification verifications.
- **Ranks**: Developer ranking information based on verified achievements and badges.
- **Evaluations**: Developer assessment data, including badge progress and completed tests.

Below is the current database design diagram showing the relationships between these key entities:

![Database Design Diagram](https://github.com/user-attachments/assets/309d528c-cb3d-4420-bb12-e1d5b59086be)


As the platform grows, additional tables and relationships will be introduced, such as for tracking payments or more detailed search histories.

---

## Future Enhancements

- **Caching**: Implement caching mechanisms (e.g., Redis) to optimize database performance for frequently accessed data, such as developer rankings.
- **Scalability**: Introduce load balancing and horizontal scaling to ensure high availability as the platform grows.
- **Monitoring and Logging**: Set up monitoring (using tools like **Prometheus** or **New Relic**) and centralized logging for performance and error tracking.

---

*This architecture document will be updated as the platform evolves, with potential revisions based on new technology decisions, third-party integrations, and scaling considerations.*

---

This page provides a solid overview of the current architectural decisions and future plans for DevRank. You can add it as the **Architecture** page in your GitHub Wiki by creating a new page and pasting this content.