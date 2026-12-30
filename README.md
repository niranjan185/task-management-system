# Team Task Manager

A MERN application for organizing team projects and tracking tasks through `todo`, `in-progress` and `done`. The Express API restricts project creation, editing and deletion to admins.

## Local development

Install Node.js and npm and prepare a MongoDB development database.

1. In `server/.env`, set `MONGO_URI` to your database URI, `JWT_SECRET` to a fresh random secret and `PORT` to `5000`.
2. In `client/.env`, set `VITE_API_URL=http://localhost:5000/api`. The [Axios client](client/src/services/api.js) otherwise falls back to a hosted API.
3. Start the backend from the repository root.

```sh
cd server
npm install
npm start
```

In another terminal, start the React client from the repository root.

```sh
cd client
npm install
npm run dev
```

Open the URL printed by Vite. Sign in with a development account and inspect the browser’s network panel to confirm requests reach port 5000. With an admin account, create a project and move a task through all three states.

## API map

| Base path | Route definitions |
| --- | --- |
| `/api/auth` | [Registration, login and account lookup](server/routes/authRoutes.js) |
| `/api/projects` | [Project access and admin operations](server/routes/projectRoutes.js) |
| `/api/tasks` | [Task operations](server/routes/taskRoutes.js) |

## Railway deployment

Deploy `server` and `client` as separate services. Configure database and JWT credentials only on the server. Set the client’s `VITE_API_URL` to the public HTTPS API URL including `/api` before running `npm run build`. Rebuild after changing this value. The client start script uses the service’s `PORT` variable.
