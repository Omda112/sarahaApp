# Saraha App — Anonymous Messaging REST API

A backend application inspired by Sarahah, designed to support anonymous messaging, user authentication, and account management through a modular REST API.

## Features

- User registration and login.
- JWT-based authentication and role-based authorization middleware.
- Email verification using confirmation tokens.
- Anonymous message submission and retrieval.
- User profile management and profile sharing.
- Password hashing using bcrypt.
- Phone number encryption using AES during registration.
- Password change tracking and token invalidation logic.
- Account freezing through soft deletion.
- Request validation using Joi.
- Event-driven email handling using Node.js EventEmitter.

## Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | Runtime environment |
| Express.js | REST API framework |
| MongoDB | Database |
| Mongoose | Data modeling and queries |
| JSON Web Token | Authentication |
| bcrypt | Password hashing |
| CryptoJS | AES encryption |
| Joi | Request validation |
| Nodemailer | Email delivery |
| EventEmitter | Event-driven email handling |
| Vercel | Deployment configuration |

## Architecture

The application follows a modular structure that separates routing, business logic, database models, middleware, and reusable utilities.

```text
sarahaApp/
├── index.js
├── package.json
├── vercel.json
└── src/
    ├── app.controller.js
    ├── DB/
    │   ├── connectionDB.js
    │   └── models/
    ├── middleware/
    ├── modules/
    │   ├── Users/
    │   └── messages/
    ├── service/
    └── utils/
```

### Architectural Highlights

- Feature-based organization for user and message modules.
- Separation of routing and business logic.
- Reusable authentication, authorization, and validation middleware.
- Shared utilities for token generation, hashing, encryption, and error handling.
- Event-driven separation of email delivery from user registration.

## Database Design

The application uses two MongoDB collections.

### User

Stores account information, authentication data, verification status, roles, password change timestamps, and soft deletion status.

### Message

Stores message content, a reference to the recipient, and timestamps.

### Relationships

- One user can receive multiple messages.
- Each message references one recipient through a Mongoose ObjectId.
- No sender identifier is stored in the message model.
- Mongoose population is used to retrieve selected recipient information alongside messages.

## API Endpoints

### General

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API root response |

### Users

| Method | Endpoint | Description |
|---|---|---|
| POST | `/users/signUp` | Register a new account |
| POST | `/users/signIn` | Authenticate a user |
| GET | `/users/confirmEmail/:token` | Confirm an email address |
| GET | `/users/getProfile` | Retrieve the authenticated profile |
| PATCH | `/users/updateProfile` | Update profile information |
| PATCH | `/users/updateProfile/password` | Change the account password |
| DELETE | `/users/freeze` | Freeze an account |
| GET | `/users/share/:id` | Retrieve selected user information |

### Messages

| Method | Intended Endpoint | Description |
|---|---|---|
| POST | `/message/` | Submit an anonymous message |
| GET | `/message/getM` | Retrieve received messages |

The message module is implemented, but its router mounting path currently requires correction.

## Getting Started

### Prerequisites

- Node.js 22.13.1
- npm
- A MongoDB instance
- Gmail SMTP credentials for email verification

### Installation

```bash
git clone https://github.com/Omda112/sarahaApp.git
cd sarahaApp
npm install
```

### Environment Variables

Create a `config/.env` file:

```env
PORT=3000
URI_ONLINE=your_mongodb_connection_string
SALT_ROUNDS=10
SECRET_KEY=your_encryption_secret
SIGNATURE_USER=your_user_jwt_secret
SIGNATURE_ADMIN=your_admin_jwt_secret
SIGNATURE_CONFIRMATION=your_confirmation_jwt_secret
EMAIL=your_email_address
PASSWORD=your_email_app_password
```

Do not commit environment variables or credentials to version control.

### Start the Server

```bash
npm start
```

The server is configured to listen at:

```text
http://localhost:3000
```

These setup instructions are based on the repository configuration and have not been verified through an end-to-end execution.

## Deployment

The repository includes a Vercel deployment configuration. A working production deployment has not been verified.

## Current Status and Known Limitations

This project is a backend learning project demonstrating REST API development, database modeling, authentication concepts, and modular architecture.

The current implementation requires further work before production use, including:

- Correcting password comparison during login.
- Handling missing password change timestamps during authentication.
- Correcting message router registration.
- Completing profile update responses and phone encryption handling.
- Removing sensitive debug logs and sensitive fields from API responses.
- Improving error handling and validation consistency.
- Making email confirmation URLs environment-dependent.
- Adding rate limiting and automated tests.

## License

ISC, as declared in `package.json`.
