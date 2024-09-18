# Setup and Installation

This guide provides step-by-step instructions for setting up the **DevRank** platform on your local development environment.

## Prerequisites

Before you begin, ensure you have the following installed on your machine:

### General Requirements
- **Git**: [Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- **Java 21**: [Install JDK 21](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html)
- **Maven**: [Install Maven](https://maven.apache.org/install.html)
- **PostgreSQL**: [Install PostgreSQL](https://www.postgresql.org/download/)
- **Node.js and npm**: [Install Node.js and npm](https://nodejs.org/)

---

## 1. Clone the Repository

Start by cloning the DevRank repository from GitHub to your local machine.

```bash
git clone https://github.com/yourusername/devrank.git
cd devrank
```

---

## 2. Backend Setup (Spring Boot)

### Step 1: Database Configuration

You will need to configure your **PostgreSQL** connection. Create a new database in PostgreSQL for DevRank:

```sql
CREATE DATABASE devrank;
```

### Step 2: Application Properties

Navigate to the backend directory and set up the `application.properties` file to connect to your local PostgreSQL instance. Create a file named `src/main/resources/application.properties` and add the following content (replace placeholders with your actual database credentials):

```properties
# PostgreSQL configuration
spring.datasource.url=jdbc:postgresql://localhost:5432/devrank
spring.datasource.username=your_db_username
spring.datasource.password=your_db_password
spring.jpa.hibernate.ddl-auto=update

# Hibernate
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

> **Note**: The `spring.jpa.hibernate.ddl-auto=update` will automatically create tables based on your entity classes. This may be replaced with database migration scripts (e.g., Flyway, Liquibase) in future iterations of the project.

### Step 3: Build and Run the Backend

Use Maven to install dependencies and build the Spring Boot project. Run the following commands from the root of the backend directory:

```bash
cd devrank-backend
./mvnw clean install
```

To run the application locally:

```bash
./mvnw spring-boot:run
```

By default, the backend will be available at `http://localhost:8080`.

---

## 3. Frontend Setup (React)

### Step 1: Install Dependencies

Navigate to the frontend directory and install the necessary Node.js dependencies using npm:

```bash
cd frontend
npm install
```

### Step 2: Configure Environment Variables

You can create a `.env` file in the frontend directory to store any environment-specific variables, such as the API URL of the backend. Example `.env` file:

```
REACT_APP_API_URL=http://localhost:8080/api
```

### Step 3: Run the Frontend

To start the React development server, run:

```bash
npm start
```

This will start the frontend on `http://localhost:3000`. The app will now communicate with the backend using the `REACT_APP_API_URL` specified in the `.env` file.

---

## 4. Running the Application

After both the frontend and backend are running:

- **Backend**: Accessible at `http://localhost:8080`
- **Frontend**: Accessible at `http://localhost:3000`

You can now use the application locally by interacting with the frontend, which will communicate with the backend API.

---

## 5. Future Setup Considerations

- **Database Setup Scripts**: There are no current setup scripts for the database, but these will likely be added in the future to automate schema creation and seed data.
- **Deployment**: As of now, the platform is not deployed, but deployment scripts and instructions will be provided once a hosting provider is chosen.
- **CI/CD**: Continuous integration and deployment pipelines are not yet configured but will be considered for future releases.

---

## Troubleshooting

### Common Issues

- **Database Connection Issues**:
  - Ensure that PostgreSQL is running and that the `application.properties` file has the correct database URL, username, and password.
  - Check that your PostgreSQL instance is listening on the correct port (default: 5432).

- **Port Conflicts**:
  - If `localhost:3000` or `localhost:8080` are already in use, stop the services occupying those ports or change the port in the React or Spring Boot configuration.

---

## Contact and Support

For questions or support with setting up the DevRank project, please contact:

- **Larry Devin Carter**
- Phone: (615) 388-4562
- Email: [larrydevincarter@gmail.com](mailto:larrydevincarter@gmail.com)

---

This guide will be updated as more setup details, such as database scripts and CI/CD pipelines, are finalized. Stay tuned for future updates.