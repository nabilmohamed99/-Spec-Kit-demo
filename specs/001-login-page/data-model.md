# Data Model: Login Page

## Entities

### `LoginCredentials`
Represents the data submitted by the user to authenticate.

- **email**: `string` (Format: email) - The user's email address.
- **password**: `string` (Min length: 8) - The user's password.

### `AuthResponse`
Represents the expected response from the authentication API.

- **token**: `string` - The session token (e.g., JWT).
- **user**: `User` - Basic information about the authenticated user.

### `User`
- **id**: `string` - Unique identifier.
- **email**: `string` - The user's email.
- **name**: `string` (optional) - The user's display name.

## Validation Rules

As per the specification and constitution:
- **Email**: Must not be empty. Must match a valid email regex.
- **Password**: Must not be empty. Must be at least 8 characters long.
