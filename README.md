# Skribbl Clone — Real-time Multiplayer Drawing Game (Backend)

A real-time multiplayer draw-and-guess game backend built with **Java and Spring Boot**. Players create or join rooms, one player draws while the others guess, and strokes, chat and game state are synced live over **WebSockets (STOMP)**.

> Built as an internship technical assessment.

🎮 **Live demo:** https://skribbl-frontend-blush.vercel.app
🖥️ **Frontend repo:** [hardik8909/skribbl-frontend](https://github.com/hardik8909/skribbl-frontend)

## Features

- **Room management:** create private rooms with settings (max players, rounds, draw time, word choices) and join by room ID
- **Live drawing sync:** strokes are broadcast to everyone in the room in real time
- **Live chat and guessing:** room-scoped chat channel
- **Game engine:** drawer selection, masked word hints, per-round countdown and per-player scores
- **Game phases:** `WAITING → WORD_SELECTION → DRAWING → ROUND_END → GAME_OVER`
- **Containerized:** Dockerfile for one-command deployment (deployed on Render)

## Tech stack

Java 17 · Spring Boot 4 · Spring WebSocket (STOMP + SockJS) · Spring Data MongoDB · Lombok · Docker

## Architecture

```
React client ──REST──▶ /api/rooms           (create / join / fetch room)
     │
     └──STOMP over SockJS──▶ /ws
            send  /app/draw/{roomId}         ─┐
            send  /app/chat/{roomId}          ├─▶ broker ─▶ /topic/...{roomId}  (all players in room)
            send  /app/game/{roomId}/start   ─┘
```

## API

**REST**

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/rooms` | Create a room |
| `POST` | `/api/rooms/{roomId}/join` | Join a room |
| `GET` | `/api/rooms/{roomId}` | Get room details |

**WebSocket** (endpoint `/ws`, app prefix `/app`, broker `/topic`)

| Destination | Purpose |
|---|---|
| `/app/draw/{roomId}` | Broadcast drawing strokes |
| `/app/chat/{roomId}` | Broadcast chat messages and guesses |
| `/app/game/{roomId}/start` | Start the game and broadcast the initial game state |

## Run locally

```bash
export MONGODB_URI="mongodb+srv://<user>:<password>@<cluster>/skribbl"
./mvnw spring-boot:run            # http://localhost:8080

# or with Docker
docker build -t skribbl-backend .
docker run -p 8080:8080 -e MONGODB_URI="$MONGODB_URI" skribbl-backend
```

## Project structure

```
src/main/java/skribbl_backend/
├── Controller/   REST + WebSocket controllers (room, draw, chat, game)
├── Service/      Room, game and word logic
├── Model/        Room, Player, Stroke, Point, RoomSetting
├── Dto/          Request / message payloads
├── Repository/   MongoDB repositories
├── config/       WebSocket (STOMP) and CORS config
└── enums/        GamePhase
```

## Author

**Hardik Dang**, Backend Developer (Java · Spring Boot)
[LinkedIn](https://www.linkedin.com/in/hardik-dang-a8564427a/) · [GitHub](https://github.com/hardik8909)
