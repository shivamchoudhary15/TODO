# Todo CRUD Application

A Spring Boot REST API application for managing Todo items with full CRUD (Create, Read, Update, Delete) operations using MongoDB.

## Features

- **Create** new todos
- **Read** all todos or get a specific todo by ID
- **Update** existing todos
- **Delete** todos (single or all)

## Prerequisites

- Java 17 or higher
- Maven 3.6+
- MongoDB (running on localhost:27017)

## Setup

1. Make sure MongoDB is running on your system
2. Update `application.properties` if your MongoDB is running on a different host/port
3. Run the application:
   ```bash
   mvn spring-boot:run
   ```

The application will start on `http://localhost:8080`

## API Endpoints

### Create Todo (Add)
- **POST** `/api/todos/add`
- **Body:**
  ```json
  {
    "title": "Complete project",
    "description": "Finish the Spring Boot project",
    "completed": false
  }
  ```
- **Response:** Created todo with ID and timestamps

### Get All Todos
- **GET** `/api/todos/getall`
- **Response:** List of all todos

### Get Todo by ID
- **GET** `/api/todos/get/{id}`
- **Response:** Single todo object

### Update Todo
- **PUT** `/api/todos/update/{id}`
- **Body:**
  ```json
  {
    "title": "Updated title",
    "description": "Updated description",
    "completed": true
  }
  ```
- **Response:** Updated todo object

### Delete Todo
- **DELETE** `/api/todos/delete/{id}`
- **Response:** 204 No Content

### Delete All Todos
- **DELETE** `/api/todos/deleteall`
- **Response:** 204 No Content

## Example Usage

### Create a Todo (Add)
```bash
curl -X POST http://localhost:8080/api/todos/add \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Learn Spring Boot",
    "description": "Complete Spring Boot tutorial",
    "completed": false
  }'
```

### Get All Todos
```bash
curl http://localhost:8080/api/todos/getall
```

### Get Todo by ID
```bash
curl http://localhost:8080/api/todos/get/{id}
```

### Update a Todo
```bash
curl -X PUT http://localhost:8080/api/todos/update/{id} \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Learn Spring Boot",
    "description": "Complete Spring Boot tutorial",
    "completed": true
  }'
```

### Delete a Todo
```bash
curl -X DELETE http://localhost:8080/api/todos/delete/{id}
```

### Delete All Todos
```bash
curl -X DELETE http://localhost:8080/api/todos/deleteall
```

## Project Structure

```
src/main/java/com/example/ToDo/
├── model/
│   └── Todo.java          # Todo entity
├── repository/
│   └── TodoRepository.java # MongoDB repository
├── service/
│   └── TodoService.java    # Business logic
├── controller/
│   └── TodoController.java # REST API endpoints
└── ToDoApplication.java    # Main application class
```

## Technologies Used

- Spring Boot 4.0.2
- Spring Data MongoDB
- Lombok
- Maven
