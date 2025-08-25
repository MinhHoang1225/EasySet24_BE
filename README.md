# Hotel Booking Backend

## 📂 Project Structure
```plaintext
.
├── node_modules/                    # Libraries installed from npm (auto-generated)
│
├── src/                             # Main folder containing backend source code
│   ├── config/                      # System configurations (DB, third-party...)
│   │   └── db.js                    # PostgreSQL connection using Pool + env vars
│
│   ├── controllers/                 # Handle request logic (business logic)
│   │   └── user.controller.js       # Controller for user APIs: login, register,...
│
│   ├── middlewares/                 # Middlewares executed before reaching controller
│   │   ├── auth.js                  # Authenticate users via JWT
│   │   ├── errorHandle.js           # Catch and handle global errors
│   │   ├── logger.js                # Log requests (if implemented)
│   │   ├── role.js                  # Role-based access control (admin, user...)
│   │   └── validate.js              # Validate request input (body, params...)
│
│   ├── models/                      # Define models mapping to database tables
│   │   └── user.model.js            # Model representing `users` table
│
│   ├── routes/                      # Define endpoints and map to controllers
│   │   └── user.routes.js           # User routes: POST /login, GET /profile,...
│
│   ├── utils/                       # Utility functions reused across project
│   │   ├── hash.js                  # Password hashing and comparison with bcrypt
│   │   ├── jwt.js                   # JWT creation and verification
│   │   └── app.js                   # Create Express app, attach middlewares & routes
│
├── .env                             # Environment variables (DB, PORT, JWT_SECRET...)
├── .env.example                     # Example env file for developers to reference
├── .gitignore                       # Files/folders ignored by Git (node_modules, .env,...)
├── package.json                     # Project info + dependencies + scripts
├── package-lock.json                # Lock exact versions of installed packages
├── README.md                        # Project documentation
└── server.js                        # Entry point to start server (import from app.js)

```
//

- Node.js  
- Express  
- PostgreSQL  
- JWT (Authentication)  
- ORM 
- dotenv  

// Database Setup & Migration

- Prerequisites
    + Node.js installed (>= 18 recommended)
    + PostgreSQL installed and running
    +.env file configured with database credentials:
        DB_USER=postgres
        DB_PASSWORD=your_password
        DB_NAME=booking_hotel
        DB_HOST=127.0.0.1
        DB_PORT=5432

- Sequelize CLI installed (locally):
    $ npm install --save-dev sequelize-cli

- Install dependencies:
    $ npm install

- Make sure the database exists:
    CREATE DATABASE booking_hotel;

- Run migrations:
    + Run all migrations to create tables and enum types:
        $ npx sequelize-cli db:migrate
    + Undo last migration:
        $ npx sequelize-cli db:migrate:undo
    + Undo all migrations:
        $ npx sequelize-cli db:migrate:undo:all


- Run seeders:
    + Run all seed data:
        $ npx sequelize-cli db:seed:all
    + Undo last seeder:
        $ npx sequelize-cli db:seed:undo
    + Undo all seeders:
        $ npx sequelize-cli db:seed:undo:all
