# CodeCollab

A real-time collaborative code editor and workspace platform built with React, Node.js, MongoDB, Yjs CRDTs, Socket.IO, and Docker-sandboxed code execution.

---

## Features

- **Real-Time Collaborative Editing:** Multi-user code editing powered by Monaco Editor and Yjs (`y-monaco` / `y-websocket`) with conflict-free synchronization.
- **Live Presence & Team Chat:** See active collaborators in the workspace and communicate in real time via Socket.IO.
- **Sandboxed Code Execution:** Run **Python**, **JavaScript**, **C**, and **Java** code inside isolated Docker containers with memory, CPU, network, and timeout limits.
- **Workspace & Role Management:** Create workspaces, invite team members, and manage permissions per workspace.
- **Version History & Activity Analytics:** Track file versions, workspace activity feeds, and contribution heatmaps.
- **Project Upload & Download:** Upload existing project folders or download workspace files as archives.
- **AI Code Explanation:** Built-in code explanation and project analysis endpoints powered by Anthropic and Groq SDKs.
- **Authentication:** JWT-based user registration, login, and password reset flows.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, React Router v6, Monaco Editor, Yjs, Socket.IO Client, Tailwind CSS, Framer Motion, Axios |
| **Backend** | Node.js, Express 5, MongoDB (Mongoose), Socket.IO, JWT, bcryptjs, Multer, AdmZip, Nodemailer, Resend |
| **Code Runner** | Express 5, Docker CLI (`python:3.10`, `node:18`, `gcc:latest`, `eclipse-temurin:17`) |
| **AI Integrations** | Anthropic SDK (`@anthropic-ai/sdk`), Groq SDK (`groq-sdk`) |

---

## Project Structure

```text
CodeCollab-main/
├── frontend/          # React web application (Monaco + Yjs + Tailwind CSS)
├── backend/           # Express API, MongoDB models, Socket.IO, & AI controllers
├── code-runner/       # Docker-based code execution microservice (port 5001)
├── vercel.json        # Vercel SPA rewrite configuration
└── .gitignore
```

---

## Prerequisites

- **Node.js** (v18 or later) and **npm**
- **MongoDB** (local instance or MongoDB Atlas URI)
- **Docker Desktop** (required for the `code-runner` service)

---

## Getting Started (Local Setup)

### 1. Clone the repository

```bash
git clone [https://github.com/sudhanshuSinghS/CodeCollab-Pre-Final-year-project-.git](https://github.com/sudhanshuSinghS/CodeCollab-Pre-Final-year-project-.git)
cd CodeCollab-Pre-Final-year-project-
```

### 2. Configure and start the Backend (`port 5000`)

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/` with your configuration:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

*(Add any optional email or AI API keys used by your controllers, such as `GROQ_API_KEY`, `ANTHROPIC_API_KEY`, or `RESEND_API_KEY`.)*

Start the backend server:

```bash
npm run dev
```

### 3. Start the Code Runner (`port 5001`)

Make sure Docker Desktop is running, then open a second terminal:

```bash
cd code-runner
npm install
npm start
```

Pull the language images used by the runner if they are not already cached locally:

```bash
docker pull python:3.10
docker pull node:18
docker pull gcc:latest
docker pull eclipse-temurin:17
```

### 4. Start the Frontend (`port 3000`)

Open a third terminal:

```bash
cd frontend
npm install
npm start
```

*(To point the frontend to your local backend during development, update `BASE_URL` in `frontend/src/api/base.js` to `http://localhost:5000`.)*

---

## Deployment

- **Frontend:** Configured for Vercel via `vercel.json` (set the Root Directory to `frontend` in Vercel).
- **Backend:** Deployable to Render or any Node.js host with `MONGO_URI` and `JWT_SECRET` set in environment variables.
- **Code Runner:** Requires a host with Docker daemon access to spawn execution containers.

---

## Author

- **Sudhanshu Singh** — [sudhanshuSinghS](https://github.com/sudhanshuSinghS)
