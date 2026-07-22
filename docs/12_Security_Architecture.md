Security Decisions

Before writing authentication, define the rules.

Examples:

Passwords are hashed (bcrypt).
JWT access tokens are short-lived.
Refresh tokens are stored securely.
File uploads are validated.
Input is validated before reaching controllers.
Authorization checks ownership before editing or deleting issues.
Rate limiting protects authentication endpoints.

Planning these now makes implementation smoother.

Naming Conventions

Agree on names now.

Use:

Issue
Support
Amplify
Discussion
Category
Anonymous Profile
