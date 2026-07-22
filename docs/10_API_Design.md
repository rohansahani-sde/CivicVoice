API Philosophy

Every action should answer:

What resource am I working with?

Examples:

Authentication

POST /api/auth/register

POST /api/auth/login

POST /api/auth/logout

Issues

POST /api/issues

GET /api/issues

GET /api/issues/:id

PATCH /api/issues/:id

DELETE /api/issues/:id

Support

POST /api/issues/:id/support

DELETE /api/issues/:id/support

Discussion

POST /api/issues/:id/comments

GET /api/issues/:id/comments

Follow

POST /api/issues/:id/follow

DELETE /api/issues/:id/follow