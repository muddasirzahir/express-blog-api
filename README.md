# Express Blog API

A blog REST API built with **Node.js, Express, and MongoDB (Mongoose)** — supports tags and publish drafts.

## Features

- CRUD for blog posts
- Filter by tag and published status (`?tag=react&published=true`)
- Mongoose schema with timestamps

## Run

```bash
npm install
cp .env.example .env
npm run dev
```

## Endpoints

| Method | Route              | Description            |
| ------ | ------------------ | ---------------------- |
| GET    | `/api/posts`       | List posts (filterable)|
| GET    | `/api/posts/:id`   | Get one post           |
| POST   | `/api/posts`       | Create a post          |
| PUT    | `/api/posts/:id`   | Update a post          |
| DELETE | `/api/posts/:id`   | Delete a post          |
