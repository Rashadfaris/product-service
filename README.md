# Product Service

A Spring Boot microservice providing RESTful CRUD operations for Product management.

## Features

- RESTful API endpoints for Product CRUD operations
- H2 in-memory/file-based database
- Spring Data JPA for data persistence
- Spring Boot 4.0.2

## API Endpoints

### Base URL
```
http://localhost:8081/api/products
```

### Endpoints

1. **Create Product** (POST)
   ```
   POST /api/products
   Content-Type: application/json
   
   {
     "name": "Laptop",
     "price": 999.99
   }
   ```

2. **Get All Products** (GET)
   ```
   GET /api/products
   ```

3. **Get Product by ID** (GET)
   ```
   GET /api/products/{id}
   ```

4. **Delete Product** (DELETE)
   ```
   DELETE /api/products/{id}
   ```

## Technology Stack

- Java 17
- Spring Boot 4.0.2
- Spring Data JPA
- H2 Database
- Maven

## Getting Started

### Prerequisites

- Java 17 or higher
- Maven (or use Maven Wrapper included)

### Running the Application

1. Navigate to the project directory:
   ```bash
   cd product-service
   ```

2. Run using Maven Wrapper:
   ```bash
   .\mvnw.cmd spring-boot:run
   ```

   Or on Linux/Mac:
   ```bash
   ./mvnw spring-boot:run
   ```

3. The application will start on port 8081:
   ```
   http://localhost:8081
   ```

### H2 Database Console

Access the H2 console at:
```
http://localhost:8081/h2-console
```

**Connection Settings:**
- JDBC URL: `jdbc:h2:file:./data/productdb`
- Username: `sa`
- Password: (leave empty)

## Project Structure

```
product-service/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/sliit/product_service/
│   │   │       ├── controller/     # REST Controllers
│   │   │       ├── entity/         # JPA Entities
│   │   │       ├── repository/     # Data Repositories
│   │   │       └── ProductServiceApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
└── pom.xml
```

## License

This project is for educational purposes.

