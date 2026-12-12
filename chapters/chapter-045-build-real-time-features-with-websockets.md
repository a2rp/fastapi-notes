# Chapter 045: Build Real-Time Features with WebSockets

## HTTP requests versus a WebSocket connection

A typical HTTP interaction is request followed by response, then the connection can close. A WebSocket begins with a handshake and, when accepted, keeps a two-way connection open. The client and server can send messages over that connection. This is useful for live chat, collaborative updates, or dashboards, but a normal HTTP API is simpler for ordinary reads and writes.

## Create a small echo endpoint

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    try:
        while True:
            message = await websocket.receive_text()
            await websocket.send_text(f"You sent: {message}")
    except WebSocketDisconnect:
        print("client disconnected")
```

The endpoint accepts the connection, waits for text messages, and replies. `WebSocketDisconnect` is a normal lifecycle event when the client closes the connection. Do not log private message contents in a production service unless there is a clear, consented reason and safe retention policy.

FastAPI can send and receive JSON data too. Define a schema or validate message payloads explicitly; WebSocket messages should not be trusted just because the connection is already open.

## Authentication and scaling

Authenticate and authorize a WebSocket before granting access to sensitive channels. A long-lived connection needs a plan for token expiry, revocation, reconnects, and permission changes. With multiple server workers, an in-memory list of connections exists only inside one process. Broadcasting across workers needs a shared messaging mechanism.

WebSocket connections use resources while open. Set sensible connection limits, heartbeat behavior, and cleanup. If the client only needs occasional updates, polling or server-sent events may be easier to operate.

## Exercises with solutions

### Exercise 1: Select a transport

Which is a better fit for a live two-way chat where either side can send messages at any time?

**Solution:** A WebSocket is a natural fit because it keeps a two-way connection open.

### Exercise 2: Handle normal closure

Which exception can indicate that a WebSocket client disconnected?

**Solution:** `WebSocketDisconnect`.

### Exercise 3: Share connections across workers

Will a Python list of connections in one worker automatically contain connections opened by another worker?

**Solution:** No. Each worker has its own memory; cross-worker messaging needs a shared mechanism.

## Coding challenge: Make a JSON echo socket

Create an endpoint that receives JSON and returns the same data with an `echo` field:

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

@app.websocket("/ws/json")
async def json_echo(websocket: WebSocket):
    await websocket.accept()
    try:
        while True:
            payload = await websocket.receive_json()
            await websocket.send_json({"echo": payload})
    except WebSocketDisconnect:
        pass
```

Connect a test client and send `{"message":"hello"}`. **Expected response:** `{"echo":{"message":"hello"}}`. A production endpoint should validate the incoming shape, limit message size, authorize the connection, and log disconnects appropriately.

## Recap

WebSockets provide a persistent, two-way connection. Accept, validate each message, handle normal disconnects, and design authentication and scaling explicitly. Use them when real-time communication is needed, not automatically for every endpoint. Next, stream large or live HTTP responses.

## References

- [WebSockets](https://fastapi.tiangolo.com/advanced/websockets/)
