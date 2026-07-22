Architecture

Our architecture will be:

                React Frontend
                       │
                  REST API (HTTPS)
                       │
                 Node.js + Express
                       │
      ┌────────────────┴──────────────┐
      │                               │
 PostgreSQL                    Cloudinary
      │                         (Images/Videos)
      │
 JWT Authentication