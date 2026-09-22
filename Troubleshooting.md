Here are the first things to check when a client or drawing doesn't behave as expected.

## An action raises ActionError

Read `client.snapshot` immediately before the action. Choosing, guessing, drawing, and owner actions each have their own role and phase requirements. State can change while you await something, so a previously valid action can still be rejected.

Drawing playback also raises `ActionError` if its turn changes. Let it stop and wait for another eligible turn.

## A callback is rejected

Handlers and deferred text builders must use `async def`. A synchronous function that returns a coroutine still counts as synchronous. Async generators aren't handlers either.

A deferred builder must eventually return a string containing 1 to 100 characters.

## A queue fills up

`QueueFull` can come from chat requests or the event buffer. Reduce the amount of queued work or adjust `chat_queue_size` / `event_buffer`. Event buffer exhaustion closes the connection, so shortening slow handlers is usually a better first step than only increasing capacity.

## The connection ends

Await `wait_closed()` from your main task to receive the error after cleanup. `ConnectionFailed` reports setup failures, `MatchmakingError.status` preserves an HTTP status, and `JoinRejected.code` preserves a server rejection code. A `ProtocolError` means received data didn't match the expected format.

There is no automatic reconnection. Use `rejoin()` when you want a fresh login to the last known lobby. It keeps handlers but cancels queued sends.

## An image install or conversion fails

Install the `images` or `cli` extra for image support. If pip is building from source, you'll also need Rust and the platform's linker; see [Getting started](Getting-started).

The supported input formats are PNG, JPEG, and GIF. GIF conversion uses the first frame. Preview export is PNG even if you choose a different filename extension.

A drawing that looks fine locally may have slightly different antialiasing in the browser. Use the generated preview to check the plan, and keep in mind that network delays aren't included in its estimated send duration.

## Current limits

The transport uses the observed WebSocket protocol and the default Socket.IO namespace. It doesn't implement polling fallback. Changes to the game service may need corresponding framework updates.

Custom-word enforcement is unresolved in live testing: the server accepted the settings but offered built-in words.

If you [open an issue](https://github.com/skribblpy/skribblpy/issues), include your Python version, operating system, the exception, and a small example that reproduces the behavior.
