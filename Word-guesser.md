The word guesser is a standalone example in the checkout. It narrows candidates from hints, ranks them using word frequency and close guesses, and learns from revealed answers.

## Run it

Follow the [checkout setup](Getting-started#build-from-the-checkout), then run from the repository root:

```powershell
.venv\Scripts\python.exe -m examples.word_guesser run --max-clients 2
.venv\Scripts\python.exe -m examples.word_guesser run --max-clients 1 --lobby-id ROOM --name Guesser
.venv\Scripts\python.exe -m examples.word_guesser run --help
```

Use `.venv/bin/python` on Linux and macOS. The example isn't included in the library wheel, so installing the package alone won't give you the `examples` module.

## Useful options

| Option | Purpose |
| --- | --- |
| `--max-clients` | Number of workers, from 1 to 32. Defaults to 2. |
| `--lobby-id` | Join a specific lobby instead of public matchmaking. |
| `--name` | Set the player name. |
| `--language` | Set the matchmaking language ID. Defaults to `0`. |
| `--database` | Use a different word JSON file. |
| `--statistics` | Use a different observation-count JSON file. |
| `--startup-delay` | Space worker starts apart. Defaults to 10 seconds. |
| `--lobby-delay` | Delay between lobby attempts. Defaults to 10 seconds. |
| `--message-interval` | Set chat/guess pacing. Defaults to 1 second. |

## Words and statistics

The bundled `words.json` and `words.stats.json` are used by default. If you choose a database and omit `--statistics`, the statistics path is derived from that database name, such as `custom.json` and `custom.stats.json`.

The database is an array of records with a nonempty `word` string. The example preserves existing records and adds word metadata when learning an answer. Statistics store a file-format version, total observations, and a per-word count mapping.

Workers can share these files. Writes use lock files and atomic replacement, so simultaneous observations don't overwrite one another. Use copies if you want an experimental run to leave the bundled data alone.

## Reading the logs

Each worker reports its bot number and session number, so you can follow reconnects without mixing up clients. Lines look like this:

```text
12:34:56 [Bot 01] [Session 2] Joined lobby 'ROOM'.
12:34:57 [Bot 01] [Session 2] Guessed 'cat' for hint 'c_t' (turn 3).
12:34:58 [Bot 01] [Session 2] Correct! The answer was 'cat'.
```

The logs cover player joins and departures, chat, successful sends, close guesses, answer counts, learned words, turn and round endings, match placement, and why a worker leaves or reconnects. A sent guess means the socket write completed; the separate correct-answer message comes from the server result.

A single worker also prints hints and remaining candidate counts. Those summaries are quiet when you run multiple workers. Colors are enabled in a terminal and omitted when output is redirected. Set `NO_COLOR` to disable them.

## Worker behavior

A worker leaves when it's assigned to draw, alone in a room, or targeted by a vote-kick. Guess tasks are cancelled when the turn ends or the worker leaves. New hints and close guesses affect candidate selection.

Ctrl+C shuts down the pool and waits for in-progress file writes. The example also respects server join rejections; it isn't designed to bypass cooldowns or connection limits.

[Browse the example source](https://github.com/skribblpy/skribblpy/tree/master/examples/word_guesser).
