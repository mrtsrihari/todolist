# Todo Flow (MERN)

Custom-designed todo board built with Express, MongoDB, React, and Vite.

## Setup

1) Install dependencies
```
cd server && npm install
cd ../client && npm install
```

2) Environment
- Copy `server/env.example` to `server/.env` and adjust `MONGO_URI` if needed.
- API defaults to `http://localhost:5000`, UI to `http://localhost:5173`.

3) Run locally (two terminals)
```
cd server && npm run dev
cd client && npm run dev
```

## API
- `GET /api/todos` list all
- `POST /api/todos` create (title required)
- `PATCH /api/todos/:id` update fields
- `DELETE /api/todos/:id` remove

## Notes
- CORS is restricted to `CLIENT_ORIGIN` (defaults to Vite dev URL).
- Mongo connection string falls back to `mongodb://localhost:27017/todo_app`.




