# User-Role CRUD API

This is a Node.js API for managing Users and Roles with CRUD operations, including soft delete.

## Setup

1. Ensure MongoDB is running locally on port 27017.
2. Install dependencies: `npm install`
3. Start the server: `npm start`

The server will run on http://localhost:3000

## API Endpoints

### Users

- `POST /users` - Create a new user
- `GET /users` - Get all users (optional query: ?username=partial_username)
- `GET /users/:id` - Get user by ID
- `PUT /users/:id` - Update user by ID
- `DELETE /users/:id` - Soft delete user by ID

### Roles

- `POST /roles` - Create a new role
- `GET /roles` - Get all roles
- `GET /roles/:id` - Get role by ID
- `PUT /roles/:id` - Update role by ID
- `DELETE /roles/:id` - Soft delete role by ID

## User Schema

- username: string, unique, required
- password: string, required
- email: string, required, unique
- fullName: string, default: ""
- avatarUrl: string, default: "https://i.sstatic.net/l60Hf.png"
- status: boolean, default: false
- role: ObjectId (ref to Role)
- loginCount: number, default: 0, min: 0
- isDeleted: boolean, default: false
- createdAt, updatedAt (timestamps)

## Role Schema

- name: string, unique, required
- description: string, default: ""
- isDeleted: boolean, default: false
- createdAt, updatedAt (timestamps)

## Notes

- Soft delete sets `isDeleted` to true instead of removing the document.
- All queries filter out deleted items.
- User's getAll supports partial username search (case-insensitive).