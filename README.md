# IdeaVault Server

Express and MongoDB API for the IdeaVault startup idea sharing platform.

## Features

- JWT token generation for email/password and Google login flows.
- Protected idea create, update, and delete endpoints.
- Protected comment create, update, and delete endpoints.
- Search ideas by title and filter by category.
- MongoDB Atlas persistence for ideas and comments.
- Owner-only updates and deletes for protected resources.

## Run Locally

```bash
npm install
npm run dev
```

Default URL: `http://localhost:5000`

## Environment Variables

Copy `.env.example` to `.env` and set:

- `PORT`
- `JWT_SECRET`
- `MONGODB_URI`
- `DB_NAME`....
