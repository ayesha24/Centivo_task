# User API

This is a Node.js Express API that connects to MongoDB and retrieves user details by ID.  
The API only returns users whose age is greater than 21. It also handles invalid ObjectId errors and returns proper 404 responses when a user is not found.

### Endpoint
- `GET /users/:id` → returns user details if found and age > 21

### Example User Schema
```json
{
  "_id": "650f31c4d1c9ab2b4f9e8765",
  "name": "John Doe",
  "email": "johndoe@email.com",
  "age": 30
}
