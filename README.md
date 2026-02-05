# Movie API - RESTful Backend Application

A simple Java backend application that implements a RESTful API for managing a movie collection, similar to Netflix. This application uses Spring Boot and provides CRUD operations for movies with input validation.

## Features

- **Movie Management**: Add, retrieve, update, and delete movies
- **In-Memory Storage**: Uses ArrayList for data storage (no database required)
- **Input Validation**: Validates movie data before adding to the collection
- **RESTful API**: Follows REST principles with proper HTTP methods
- **Sample Data**: Pre-populated with 3 sample movies

## Technology Stack

- Java 17
- Spring Boot 3.2.0
- Maven
- Spring Validation
- In-memory data storage (ArrayList)

## API Endpoints

### Base URL: `http://localhost:8080/api/movies`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Get all movies |
| GET | `/{id}` | Get a specific movie by ID |
| POST | `/` | Add a new movie |
| PUT | `/{id}` | Update an existing movie |
| DELETE | `/{id}` | Delete a movie |
| GET | `/genre/{genre}` | Get movies by genre |
| GET | `/available` | Get all available movies |

## Movie Model

```json
{
  "id": 1,
  "title": "Movie Title",
  "description": "Movie description (min 10, max 1000 characters)",
  "director": "Director Name",
  "releaseYear": 2023,
  "durationMinutes": 120,
  "genre": "Action",
  "rating": 8.5,
  "available": true
}
```

### Validation Rules

- **title**: Required, 1-200 characters
- **description**: Required, 10-1000 characters  
- **director**: Required, 2-100 characters
- **releaseYear**: Required
- **durationMinutes**: Required, must be positive

## How to Run

### Prerequisites

- Java 17 or higher
- Maven 3.6 or higher

### Steps

1. **Clone or download the project** to your local machine

2. **Navigate to the project directory**:
   ```bash
   cd "d:\Java TASK"
   ```

3. **Build the project**:
   ```bash
   mvn clean compile
   ```

4. **Run the application**:
   ```bash
   mvn spring-boot:run
   ```

5. **Access the API**: The application will start on `http://localhost:8080`

## Sample API Usage

### Get all movies
```bash
curl -X GET http://localhost:8080/api/movies
```

### Get a specific movie
```bash
curl -X GET http://localhost:8080/api/movies/1
```

### Add a new movie
```bash
curl -X POST http://localhost:8080/api/movies \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Inception",
    "description": "A thief who steals corporate secrets through dream-sharing technology is given the inverse task of planting an idea into the mind of a C.E.O.",
    "director": "Christopher Nolan",
    "releaseYear": 2010,
    "durationMinutes": 148,
    "genre": "Sci-Fi"
  }'
```

### Update a movie
```bash
curl -X PUT http://localhost:8080/api/movies/1 \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Updated Movie Title",
    "description": "Updated description",
    "director": "Updated Director",
    "releaseYear": 2023,
    "durationMinutes": 120,
    "genre": "Drama",
    "rating": 9.0,
    "available": true
  }'
```

### Delete a movie
```bash
curl -X DELETE http://localhost:8080/api/movies/1
```

## Project Structure

```
src/
├── main/
│   ├── java/com/example/movieapi/
│   │   ├── MovieApiApplication.java     # Main application class
│   │   ├── controller/
│   │   │   └── MovieController.java     # REST API endpoints
│   │   ├── service/
│   │   │   └── MovieService.java        # Business logic and data storage
│   │   └── model/
│   │       └── Movie.java               # Movie entity with validation
│   └── resources/
│       └── application.properties       # Application configuration
└── test/                                # Test classes (not implemented)
```

## Implementation Details

### Data Storage
- Uses `ArrayList<Movie>` for in-memory storage
- `AtomicLong` for generating unique IDs
- Sample data is automatically loaded on application startup

### Validation
- Uses Spring Boot Validation (`jakarta.validation`)
- Validation annotations on Movie model fields
- Returns appropriate HTTP status codes for validation errors

### Error Handling
- Basic error handling in controller methods
- Returns 404 for non-existent resources
- Returns 400 for validation errors

## Trade-offs and Considerations

### Advantages
- **Simple Setup**: No database required, easy to run
- **Fast Development**: In-memory storage is quick to implement
- **Good for Learning**: Clear separation of concerns
- **RESTful Design**: Follows REST principles

### Limitations
- **Data Persistence**: Data is lost when application restarts
- **Scalability**: Not suitable for production with large datasets
- **Concurrency**: No thread-safe operations beyond basic AtomicLong
- **No Authentication**: API is open to all requests

### Potential Improvements
- Add database persistence (H2, PostgreSQL)
- Implement user authentication and authorization
- Add pagination for large movie collections
- Implement more sophisticated search functionality
- Add unit and integration tests

## Testing the Application

You can test the API using:
- curl commands (as shown above)
- Postman or similar API testing tools
- Web browser for GET requests

The application starts with 3 sample movies that you can immediately interact with.

## Deployment

For production deployment, consider:
- Containerizing with Docker
- Using a cloud platform (AWS, Azure, Google Cloud)
- Adding a proper database
- Implementing security measures
- Setting up monitoring and logging

## License

This project is for educational purposes. Feel free to modify and use it as needed.
