Start with **CPython 3.14 or later** and a virtual environment. The checks run on CPython 3.14 with the standard GIL build.

## Install a published package

For a published release, these PowerShell commands create an environment and install the core library:

```powershell
py -3.14 -m venv .venv
.venv\Scripts\python.exe -m pip install skribblpy
```

On Linux and macOS, create the environment with `python3.14 -m venv .venv` and use `.venv/bin/python` for the commands below.

Pick the extra that fits what you're building:

| Install | Includes |
| --- | --- |
| `skribblpy` | The async client and gameplay API; depends on aiohttp. |
| `skribblpy[images]` | Image conversion and rendering; adds NumPy. |
| `skribblpy[cli]` | Image support and the argly command-line tools. |

```powershell
.venv\Scripts\python.exe -m pip install 'skribblpy[cli]'
```

Pillow is only a development dependency. A matching wheel includes the Rust extension, so you won't need a compiler to install that wheel. If a release or a matching wheel isn't available, build from the checkout instead.

## Build from the checkout

Source builds need Rust and a native linker, even for a core-only install. The checked-in toolchain file selects the Rust version.

- Windows: install the Visual Studio C++ build tools.
- macOS: install the Xcode command-line tools.
- Linux: install a C linker and the usual development toolchain.

Then run:

```powershell
git clone https://github.com/skribblpy/skribblpy.git
cd skribblpy
py -3.14 -m venv .venv
.venv\Scripts\python.exe -m pip install 'maturin>=1.15,<2'
.venv\Scripts\python.exe -m maturin develop --release --extras images,cli,dev
```

This also installs the tools used by the [word guesser](Word-guesser) and the test suite. Rebuild with `maturin develop --release` after editing Rust code.

## Your first client

Save this as `hello.py`:

```python
from asyncio import run
from skribblpy import Event, Client, EventName


async def main() -> None:
    client = Client(name='Python client', track_drawing=False)

    @client.on(EventName.LOBBY)
    async def joined(event: Event) -> None:
        print('Joined', event.snapshot.lobby_id)

    @client.on(EventName.CHAT)
    async def chat(event: Event) -> None:
        if message := event.chat:
            print(message)

    async with client:
        await client.connect()
        await client.wait_closed()


if __name__ == '__main__':
    run(main())
```

Run it with `.venv\Scripts\python.exe hello.py` on Windows, or `.venv/bin/python hello.py` on Linux and macOS.

`connect()` uses public matchmaking. To join a particular room, use `connect('ROOM')`. To create a private lobby, use `connect(create_private=True)`.

The context manager closes the client when you leave it. Entering the context doesn't connect automatically. Register your handlers before calling `connect()`.

## Wheel targets

| Platform | Architecture | Target |
| --- | --- | --- |
| Windows | x64 | Native Windows wheel |
| Linux | x64 | manylinux, glibc 2.28 or later |
| macOS | Intel x64 | Native Intel wheel |

These are the configured release targets. Check the [Tests workflow](https://github.com/skribblpy/skribblpy/actions/workflows/tests.yml) and the files attached to a release for build availability. Alpine/musl, other architectures, PyPy, and free-threaded Python are outside the test matrix.

Next: [Events and lifecycle](Events-and-lifecycle).
