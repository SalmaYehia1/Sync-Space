# Sync-Space

**A real-time collaboration platform: private rooms with live chat, a shared whiteboard and file sharing.**

Sync-Space lets a group create a room, invite others with a join code, and work together live:
everyone chats, draws on the same whiteboard and shares files, and every change appears for the
others in real time. The room admin controls who can edit, and can end or resume the session.

![Java](https://img.shields.io/badge/Java-21-orange) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4-6DB33F) ![React](https://img.shields.io/badge/React-19-61DAFB) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791) ![MongoDB](https://img.shields.io/badge/MongoDB-chat-47A248) ![Redis](https://img.shields.io/badge/Redis-pub%2Fsub-DC382D) ![Yjs](https://img.shields.io/badge/Yjs-CRDT-yellow)

---

## Features

| Area | What it does |
|---|---|
| **Accounts** | Sign up and log in; stateless JWT authentication on every REST call and WebSocket connection. |
| **Rooms** | Create a room, join with a code, see your rooms and the member list. The admin can **end** and **resume** a session. |
| **Roles** | `ADMIN`, `CONTRIBUTOR` and `MEMBER`. The admin can promote members to contributors, who may edit the whiteboard. |
| **Live chat** | Messages over WebSocket (STOMP), stored in MongoDB, with paged history and *catch-up* for missed messages after a reconnect. |
| **Shared whiteboard** | Excalidraw canvas synced with **Yjs** (a CRDT), so simultaneous edits merge without conflicts. Updates and snapshots are saved so a room's board survives restarts. |
| **File sharing** | Upload files into a room and share them in the chat. |
| **Horizontal scaling** | Chat messages are fanned out through **Redis pub/sub**, so several backend instances can serve the same room. |

## Architecture

```
                ┌──────────────────────────── React + Vite (port 5173) ────────────────────────────┐
                │  Pages: Login · Signup · My Rooms · Room hub · Chat room + shared whiteboard      │
                └───────┬───────────────────────┬──────────────────────────────┬───────────────────┘
                 REST (axios, JWT)        STOMP over SockJS                y-websocket (Yjs)
                        │                       │                              │
                ┌───────▼───────────────────────▼──────────┐          ┌────────▼──────────┐
                │      Spring Boot backend (port 8080)      │◄─────────│ Node Yjs server    │
                │ Auth · Rooms · Roles · Chat · Files ·     │ checks   │ (port 1234)        │
                │ Whiteboard persistence · JWT security     │ room     │ room-<id> docs     │
                └──┬──────────────┬──────────────┬──────────┘ access   └───────────────────┘
                   │              │              │
            PostgreSQL 16     MongoDB        Redis
         users, rooms, roles, chat messages  pub/sub fan-out
         whiteboard snapshots                of chat between instances
```

## Tech stack

- **Backend:** Java 21, Spring Boot 4 (Web MVC, Security, WebSocket/STOMP, Data JPA, Data MongoDB, Data Redis), JJWT, Lombok, Maven
- **Real-time whiteboard server:** Node.js, `ws`, `y-websocket`, Yjs
- **Frontend:** React 19, Vite, React Router, Axios, `@stomp/stompjs` + SockJS, Excalidraw, Yjs
- **Data:** PostgreSQL (relational data), MongoDB (chat), Redis (message broadcasting)
- **Testing:** JUnit 5 + Spring Boot test slices; unit tests for all REST and WebSocket controllers

## Project structure

```
Sync-Space/
├── Sync-Space-Backend/          Spring Boot API + Node Yjs server
│   ├── src/main/java/.../
│   │   ├── controllers/         Auth, Room, Chat, ChatHistory, File, Promotion, Whiteboard
│   │   ├── services/            business logic, Redis receiver, whiteboard persistence
│   │   ├── security/            JWT filter, JWT service, WebSocket chat interceptor
│   │   ├── configurations/      Security, WebSocket, Redis, CORS, static files
│   │   ├── models/ dtos/ repositories/
│   ├── src/test/java/.../       controller unit tests
│   └── server.js                Yjs WebSocket server (checks room access with the backend)
├── sync-space-frontend/         React app (pages, components, services, api client)
└── docker-compose.yml           PostgreSQL for local development
```

## Getting started

### Prerequisites
Java 21, Maven, Node.js 18+, Docker.

### 1. Configure secrets
Secrets are never stored in the code. Copy the example file and set your own values:
```bash
cp .env.example .env    # POSTGRES_PASSWORD, DB_PASSWORD, JWT_SECRET
```
`docker compose` reads `.env` automatically. For the backend, export `DB_PASSWORD` (same value as
`POSTGRES_PASSWORD`) and `JWT_SECRET` (32+ characters) before starting it. Without them it falls back
to development-only defaults.

### 2. Start the databases
```bash
docker compose up -d                                   # PostgreSQL
docker run -d --name sync_space_mongo -p 27017:27017 mongo:7
docker run -d --name sync_space_redis -p 6379:6379 redis:7
```

### 3. Run the backend (port 8080)
```bash
cd Sync-Space-Backend
mvn spring-boot:run
```
Other settings (ports, database URLs) are in `src/main/resources/application.properties`.

### 4. Run the whiteboard sync server (port 1234)
```bash
cd Sync-Space-Backend
npm install
node server.js          # optional: YJS_PORT, BACKEND_URL
```

### 5. Run the frontend (port 5173)
```bash
cd sync-space-frontend
npm install
npm run dev
```
Open http://localhost:5173, create an account, create a room and share its code.

### Run the tests
```bash
cd Sync-Space-Backend
mvn test
```

## API overview

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register`, `/api/auth/login` | Create an account / get a JWT |
| POST | `/api/rooms/create`, `/api/rooms/join/{code}` | Create or join a room |
| GET | `/api/rooms/my-rooms`, `/api/rooms/{id}`, `/api/rooms/{id}/members` | Room data |
| POST | `/api/rooms/{id}/end`, `/api/rooms/{id}/resume` | Admin ends / resumes a session |
| POST | `/api/rooms/{id}/participants/{userId}/promote` | Admin promotes a member |
| GET | `/api/chat/history/{id}`, `/history/{id}/more`, `/catchup/{id}` | Chat history and catch-up |
| POST | `/api/files/upload` | Upload a file |
| GET / POST | `/api/rooms/{id}/whiteboard/state`, `/whiteboard/update` | Whiteboard state and binary Yjs updates |
| STOMP | send `/app/chat/{roomId}` · subscribe `/topic/room.{roomId}` | Live chat |

## Team

Built as a team project by **John Nakhla**, **John Ayman**, **Rawan Ibraheem** and **Salma Yehia**.
This repository is a fork of [John-Nakhla/Sync-Space](https://github.com/John-Nakhla/Sync-Space).
