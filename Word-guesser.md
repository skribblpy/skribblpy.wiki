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

## Worker behavior

A worker leaves when it's assigned to draw, alone in a room, or targeted by a vote-kick. Guess tasks are cancelled when the turn ends or the worker leaves. New hints and close guesses affect candidate selection.

Ctrl+C shuts down the pool and waits for in-progress file writes. The example also respects server join rejections; it isn't designed to bypass cooldowns or connection limits.

[Browse the example source](https://github.com/skribblpy/skribblpy/tree/master/examples/word_guesser).
