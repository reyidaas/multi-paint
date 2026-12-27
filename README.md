# Multi Paint

A collaborative drawing app built with React, TypeScript, Express and WebSockets. Join a room to draw on the same canvas, watch other people’s cursors move and see their lines take shape point by point.

## Draw together locally

Install Node.js and npm. From the repository root, install the dependencies for both modules.

```sh
npm run install:all
```

Create `modules/server/.env` with these local settings.

```dotenv
HOST=127.0.0.1
PORT=4000
CLIENT_URL=http://localhost:3000
```

Create `modules/client/.env` with the two addresses the browser uses.

```dotenv
API_URL=http://127.0.0.1:4000
WS_URL=ws://127.0.0.1:4000
```

Run `npm start` from the root. Open [localhost:3000](http://localhost:3000) in two browser profiles, choose different usernames and join the same room. Select the drawing tool and drag across the canvas. Try changing colors, then pan the view.

## How a stroke reaches the other browser

The client uses [HTTP requests](modules/client/src/services/rooms.ts) to work with rooms. Once you enter a room, the [canvas](modules/client/src/pages/Room/components/Canvas.tsx) opens a WebSocket connection through [useWebSocketHandlers](modules/client/src/hooks/useWebSocketHandlers.ts).

The [server’s WebSocket manager](modules/server/src/models/WebSocketManager.ts) handles several kinds of messages.

| Event | Purpose |
| --- | --- |
| `JoinRoom`, `LeaveRoom` | Track who is in the room |
| `MoveCursor` | Share pointer motion independently of drawing |
| `AddLine` | Start a stroke |
| `AddLinePoint` | Extend a stroke as the pointer moves |

Separating cursor motion from line updates lets a participant point at part of the drawing without changing it.

## Development

Use `npm run dev:client` and `npm run dev:server` in separate terminals to isolate logs. Run `npm run build:all` to build both modules.

If the room list loads but strokes never arrive, check the WebSocket connection in the browser’s Network panel. Both protocols use the same [server](modules/server/src/index.ts), but the browser reads their URLs separately. Restart the client after editing its environment file.
