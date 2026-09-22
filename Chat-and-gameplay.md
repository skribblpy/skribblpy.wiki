Chat and guesses share one paced queue. Gameplay methods check your role and the current turn before sending anything.

The examples here assume a connected `client` and run inside an async function.

## Sending chat and guesses

```python
receipt = await client.send_chat('hello')
print('Sent:', receipt.text)

if client.snapshot.guessing_enabled:
    await client.send_guess('candidate')
```

Chat has a minimum one-second interval. Increasing `chat_interval` slows it down; lowering it won't bypass that minimum. Chat text must contain 1 to 100 characters.

A `SendReceipt` means the local socket write completed. It isn't a server acknowledgement or confirmation that a guess was right.

Guess outcomes arrive separately. This handler assumes `EventName` is imported:

```python
@client.on(EventName.ALL)
async def guess_result(event) -> None:
    if response := event.guess_response:
        print(response.receipt.text, response.outcome)
```

Use `GuessOutcome.INCORRECT`, `GuessOutcome.CLOSE`, and `GuessOutcome.CORRECT` for named outcomes. An echoed incorrect guess is provisional: the server may send a close-guess notification afterward. Correlation is based on observed server responses to locally sent guesses.

## Queue now, wait later

`enqueue_chat` is synchronous and returns a cancellable future:

```python
pending = client.enqueue_chat('hello when the queue reaches me')
receipt = await pending
```

It also publishes a `queued_chat` event when the request completes or fails. If you only need the event, you can leave the returned future unawaited.

An async text builder lets you choose the text when the request reaches the sender:

```python
async def build_message() -> str:
    return f'Round {client.snapshot.round}'


pending = client.enqueue_chat(build_message)
```

Builders must use `async def` and return a valid string. Don't await another send or a close operation on the same client from inside a builder. It is already running inside that client's sender.

The chat queue is bounded too. `chat_queue_size` controls its capacity. `QueueFull` means it cannot accept another request right now.

## Gameplay actions

| Method | What to know |
| --- | --- |
| `choose_word(0)` | Choose an offered word by zero-based index while you're the chooser. |
| `set_setting(SettingID.DRAW_TIME, 80)` | Change a lobby setting as owner. Confirmation arrives in later state. |
| `start_game()` | Start as owner. An optional custom-word collection needs at least five nonempty words. |
| `vote_drawing(True)` | Send a positive vote during an active drawing turn. Use `False` for a negative vote. |
| `kick(player_id)` / `ban(player_id)` | Owner actions for a player in the current snapshot. |
| `vote_kick(player_id)` | Vote to remove a player other than the owner. |
| `report(player_id, reasons)` | Send a report reason bitmask combining bits 1, 2, and 4. |
| `toggle_mute(player_id)` | Toggle the server mute setting for a player in the snapshot. |

These methods are awaitable. Use `Phase` and `SettingID` instead of raw protocol numbers where possible. An action that's unavailable in the current state raises `ActionError`.

Custom-word enforcement is still unresolved in live testing: the server accepted the settings but offered built-in words. Don't rely on a custom-only round as a confirmed server behavior.

For drawing actions, head to [Images and drawing](Images-and-drawing).
