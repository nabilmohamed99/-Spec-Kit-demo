# API Contracts: Authentication

## POST `/api/auth/login`

Authenticates a user and returns a session token.

### Request

**Headers:**
- `Content-Type: application/json`

**Body:**
```json
{
  "email": "user@example.com",
  "password": "securepassword123"
}
```

### Responses

#### 200 OK (Success)

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR...",
  "user": {
    "id": "usr_123",
    "email": "user@example.com",
    "name": "John Doe"
  }
}
```

#### 400 Bad Request (Validation Error)

```json
{
  "error": "validation_error",
  "message": "Invalid input data",
  "details": {
    "email": ["Invalid email format"]
  }
}
```

#### 401 Unauthorized (Invalid Credentials)

```json
{
  "error": "unauthorized",
  "message": "Incorrect email or password"
}
```
