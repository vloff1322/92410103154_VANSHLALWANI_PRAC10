# Practical 10 - Student Management REST API

**Student:** Vansh Lalwani  
**Enrollment No.:** 92410103154  
**Subject:** 01CE1523 - .NET Technologies  
**Experiment 10:** Develop Student Management REST API using ASP.NET Core with Middleware and REST API Endpoints.

## Features
- REST endpoints for listing, retrieving, creating, updating and deleting students.
- Data Annotation validation for student details.
- In-memory student service backed by a thread-safe ConcurrentDictionary.
- Request logging middleware.
- Centralized exception-handling middleware that returns a JSON error response.
- Swagger UI in the Development environment.

## Run locally
1. Install the .NET 8 SDK.
2. From the project directory, run:
   ```bash
   dotnet restore
   dotnet run
   ```
3. Open the Swagger UI URL printed by the application (the launch profile opens `/swagger`).

## API endpoints
- `GET /api/students` - list all students.
- `GET /api/students/{id}` - retrieve one student.
- `POST /api/students` - create a student.
- `PUT /api/students/{id}` - update a student.
- `DELETE /api/students/{id}` - delete a student.

## Notes
The sample implementation stores data in memory, so changes are reset when the application restarts. The project file includes the Swashbuckle package required by `AddSwaggerGen()` and `UseSwagger()`.
