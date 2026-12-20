# User Management API

## Project Overview

The User Management API is a backend application developed using Python, FastAPI, and MySQL.

It provides REST APIs to create, retrieve, update, and delete user records. It also supports pagination, searching, input validation, duplicate email prevention, and secure password hashing.

## Technology Stack

- **Programming Language:** Python
- **Backend Framework:** FastAPI
- **Database:** MySQL
- **ORM:** SQLAlchemy
- **Database Driver:** PyMySQL
- **Data Validation:** Pydantic
- **Password Security:** Passlib with bcrypt
- **API Testing:** Postman
- **API Documentation:** Swagger UI

## Features

- Create a new user.
- Retrieve all users.
- Retrieve users with pagination.
- Search users by first name, last name, or email.
- Retrieve a user by ID.
- Update user details.
- Activate or deactivate a user.
- Delete a user.
- Validate email addresses and required fields.
- Prevent duplicate email registrations.
- Hash passwords before storing them.
- Exclude passwords from API responses.

## User Data Fields

The application manages the following user information:

- ID
- First Name
- Last Name
- Email
- Phone Number
- Password
- Role
- Status
- Created At
- Updated At

## Project Structure

```text
UserManagementAPI/
│
├── app/
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   └── security.py
│
├── venv/
├── .env
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone 5. https://github.com/praneetrk/-UserManagementAPI.git
```

### 2. Navigate to the Project

```bash
cd UserManagementAPI
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
pip install fastapi uvicorn sqlalchemy pymysql python-dotenv "passlib[bcrypt]" email-validator
```

### 6. Configure MySQL

Create the database in MySQL:

```sql
CREATE DATABASE user_management;
```

### 7. Configure Environment Variables

Create a `.env` file in the project root directory.

Add the following configuration:

```env
MYSQL_USER=root
MYSQL_PASSWORD=your_mysql_password
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306
MYSQL_DATABASE=user_management
```

Replace `your_mysql_password` with your actual MySQL password.

**Note:** Do not upload your `.env` file or database credentials to GitHub.

### 8. Run the Application

```bash
python -m uvicorn app.main:app --reload
```

The application will run at:

```text
http://127.0.0.1:8000
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/users` | Create a user |
| GET | `/users` | Retrieve all users |
| GET | `/users?skip=0&limit=10` | Retrieve users with pagination |
| GET | `/users?search=name` | Search users |
| GET | `/users/{user_id}` | Retrieve a user by ID |
| PUT | `/users/{user_id}` | Update user details |
| PATCH | `/users/{user_id}/status` | Update user status |
| DELETE | `/users/{user_id}` | Delete a user |

## API Documentation

FastAPI automatically generates interactive API documentation.

Swagger UI:

```text
http://127.0.0.1:8000/docs
```

OpenAPI JSON:

```text
http://127.0.0.1:8000/openapi.json
```

## Security and Validation

- Passwords are hashed using bcrypt before database storage.
- Passwords are excluded from API responses.
- Email addresses are validated.
- Duplicate email registrations are prevented.
- Passwords must contain at least eight characters.
- User status is restricted to `active` or `inactive`.
- Database credentials are maintained in environment variables.

## Testing

The API endpoints were tested using Postman.

Testing includes:

- Successful user creation.
- Retrieving all users.
- Pagination and search.
- Retrieving users by ID.
- Updating user details.
- Updating user status.
- Deleting users.
- Duplicate email validation.
- Invalid email validation.
- Password length validation.
- Invalid user ID handling.

## Author

Praneet Kawaldar

**Project:** User Management CRUD APIs
**Type:** Backend Development Internship Assignment
## JWT Authentication

## JWT Authentication

The project uses JWT (JSON Web Token) authentication to secure user management APIs.

### Authentication Flow

1. Register a user using POST /users.
2. Login using POST /login with email and password.
3. The server verifies the password using bcrypt.
4. If credentials are valid, the server generates an access token and a refresh token.
5. The access token expires after 30 minutes.
6. The refresh token expires after 7 days.
7. When the access token expires, the client can use POST /refresh to obtain new tokens without logging in again.

### Authentication Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| /login | POST | Generate access and refresh tokens |
| /refresh | POST | Generate new tokens using a valid refresh token |

### Protected Endpoints

The following endpoints require Bearer Token authentication:

- GET /users
- GET /users/{user_id}
- PUT /users/{user_id}
- PATCH /users/{user_id}/status
- DELETE /users/{user_id}

Registration and login endpoints are publicly accessible.

### Security Features

- Password hashing using bcrypt.
- JWT authentication using PyJWT.
- Access token expiration.
- Refresh token expiration.
- Refresh token validation and rotation.
- Bearer token verification.
- Environment variables used for storing JWT secrets.
- Passwords are never included in API responses or JWT payloads.

### Login Request

POST /login

Example request:

{
    "email": "user@example.com",
    "password": "your_password"
}

Successful login returns an access token and refresh token.

### Refresh Token Request

POST /refresh

Example request:

{
    "refresh_token": "<refresh_token>"
}

A valid refresh token returns a new access token and refresh token.

### Authorization Header

Protected requests must include:

Authorization: Bearer <access_token>
### Authentication Flow

1. Register a user using POST /users.
2. Login using POST /login with email and password.
3. The server verifies the password using bcrypt.
4. If credentials are valid, the server generates a JWT access token.
5. The token expires after 30 minutes.
6. Protected APIs require the token in the Authorization header.

### Protected Endpoints

The following endpoints require Bearer Token authentication:

- GET /users
- GET /users/{user_id}
- PUT /users/{user_id}
- PATCH /users/{user_id}/status
- DELETE /users/{user_id}

Registration and login endpoints are publicly accessible.

### Security Features

- Password hashing using bcrypt.
- JWT authentication using PyJWT.
- Token expiration.
- Bearer token verification.
- Environment variables used for storing JWT secrets.
- Passwords are never included in API responses or JWT payloads.

### Login Request

POST /login

Example request:

{
    "email": "user@example.com",
    "password": "your_password"
}

Successful login returns an access token.

### Authorization Header

Protected requests must include:

Authorization: Bearer <access_token>cd "$HOME\Desktop\UserManagementAPI"