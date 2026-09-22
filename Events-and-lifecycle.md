A client owns one connection and belongs to one asyncio event loop. Register handlers, connect, and let `wait_closed()` keep your application alive until the connection ends.

## Registering handlers

Use `async def` for handlers. These snippets assume you've created a `Client` and imported `Event` and `EventName` as shown in [Getting started](Getting-started).

```python
@client.on(EventName.HINT)
async def hint_changed(event: Event) -> None:
    print(event.snapshot.hint)


@client.on(EventName.ALL)
async def watch_events(event: Event) -> None:
    print(event.name, event.sequence)
```

Named handlers run first, then wildcard handlers. Each group runs in registration order, and each handler finishes before the next one starts. Registering the same handler twice makes it run twice. To remove one registration, use `client.off(EventName.HINT, hint_changed)`.

Synchronous handlers are rejected when you register them. Async callable objects and async methods work too. Constructors, decorators, and simple data access stay synchronous.

## Which snapshot should I read?

`event.snapshot` captures the state associated with that event. `client.snapshot` holds the latest authoritative state, which can change while a handler is awaiting something.

Use the event snapshot to understand what happened. Use the current client snapshot to decide what you can do now. Gameplay actions check the current state themselves.

Events also include raw `data`, a sequence number, and turn information. Typed accessors include `event.chat`, `event.guessed`, `event.hint_letters`, and `event.queued_chat`. Optional accessors return `None` when the event doesn't contain that kind of data. Locally correlated guess results appear in `event.guess_response`.

## Keep handlers short

Handlers can await client actions. A slow handler still holds up later handlers, though, so keep lengthy work in tasks your application owns. Use `asyncio.to_thread` for CPU-heavy Python work or blocking third-party code. The framework's image and file APIs already move blocking work off the event loop.

The event queue is bounded. If it fills, the client reports `QueueFull` and closes the connection. You can raise `event_buffer`, shorten handlers, or use the `events` constructor option to publish only the event names your application needs.

Don't wait for `client.wait_closed()` inside a handler. The dispatcher would be waiting for its own completion. Wait from your application's main task instead.

## Closing and reconnecting

`await client.close()` cancels queued messages by default. To give them a chance to drain, use `await client.close(flush=True, drain_timeout=5)`.

`wait_closed()` waits for cleanup and re-raises transport or handler failures. Cancelling the task waiting on `wait_closed()` doesn't close the connection; the async context manager is a handy way to ensure cleanup.

Reconnection is explicit. `await client.rejoin()` closes the current connection and logs into the last known lobby again. Handler registrations stay in place, but queued sends are cancelled and server state is rebuilt from the new login. There is no automatic reconnect or message replay.

Next: [Chat and gameplay](Chat-and-gameplay).
