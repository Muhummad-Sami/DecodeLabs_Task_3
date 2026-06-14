# Decode Labs Task 3 - User Service

>A small Express.js user service used for Task 3. It provides a minimal REST API to create and manage users, and connects to a MongoDB database.

## Features
- Simple REST endpoints for user management (create, read, update, delete).
- MongoDB connection via a central configuration file.
- Organized using controllers, models and routes for clarity.

## Repository structure
- [server.js](server.js) — application entry point and Express setup
- [config/db.js](config/db.js) — database connection logic
- [controllers/userController.js](controllers/userController.js) — request handlers for user routes
- [models/User.js](models/User.js) — Mongoose user model
- [routes/userRoutes.js](routes/userRoutes.js) — Express routes for user endpoints

## Prerequisites
- Node.js v14+ or later
- npm (or yarn)
- A running MongoDB instance (local or cloud)

## Installation
1. Clone the repository:

```bash
git clone <your-repo-url>
cd "Decode Labs/Task_3"
```

2. Install dependencies:

```bash
npm install
# or
yarn install
```

## Configuration
Create a `.env` file in the project root (or set environment variables). At minimum provide:

```
PORT=3000
MONGO_URI=mongodb://localhost:27017/your-db-name
```

If your project uses different env names, update them accordingly in [config/db.js](config/db.js).

## Running the app

Start the server:

```bash
npm start
# or for development with auto-reload (if using nodemon):
npm run dev
```

The server will listen on the port defined in `PORT` (default 3000).

## API Endpoints
Below are the common endpoints implemented by this project (check [routes/userRoutes.js](routes/userRoutes.js) for exact paths):

- `POST /users` — create a new user
- `GET /users` — list users
- `GET /users/:id` — get a user by id
- `PUT /users/:id` — update a user
- `DELETE /users/:id` — delete a user

Request/response formats depend on the `User` model defined in [models/User.js](models/User.js).

Example curl to create a user:

```bash
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","email":"jane@example.com"}'
```

## Development notes
- Keep business logic inside controllers and model methods.
- Use environment variables for secrets and connection strings.

## Contributing
1. Fork the repo and create a feature branch.
2. Make changes, add tests where appropriate.
3. Open a pull request describing your changes.

## License
This project does not include an explicit license. Add a `LICENSE` file if you intend to make the project public.

