# TODO app: move the database to MongoDB Atlas

Repo: https://github.com/SELVABHARATHI15/TODO
Status (29 Dec 2026): plan drafted; no code changed, Atlas not yet set up.

## Current state
- `todo-backend/server.js` (Express 5, Mongoose 9) has `mongodb://localhost:27017/todoapp` hardcoded.
- Frontend calls the backend at a hardcoded `http://localhost:4000/`.
- `.env` is already in `.gitignore`; `.env.example` is allowed.
- Mongoose 9 needs Node 20.19 or newer.

## Steps
1. Atlas: create a free cluster, a database user, add your IP to the IP access list, copy the Node.js connection string and put `/todoapp` before the `?`.
2. Code: add `dotenv`, read `process.env.MONGODB_URI`, add `.env` and `.env.example`, add a `start` script, move `nodemon` to devDependencies, update the readme.
3. Optional: copy existing local tasks across with `mongodump` / `mongorestore`.
4. Test create, list, edit, delete and confirm the documents appear in Atlas.
5. Later, optional: deploy backend and frontend. The API has no login, so a public URL lets anyone read and change tasks.
