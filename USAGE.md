# QueueFile Usage Reference

QueueFile is a small Python library that keeps a FIFO queue in a text file. Each item is serialized with `jsonpickle` and stored as one line. A `fcntl` file lock serializes access, so several threads or processes can share one queue file. It is built for simplicity, not speed.

## Quick Start

```python
from queue_file import QueueFile

q = QueueFile("/tmp/my_queue.jsonl", max_size=1000)

q.enqueue("task1")
q.enqueue({"job": "resize", "id": 7})

print(q.dequeue())   # task1
print(q.size())      # 1
```

## Installation

```
pip install queue-file
```

From a checkout of the repository, run `pip install .`. The package needs Python 3.6 or newer and the `jsonpickle` package, which is declared in `requirements.txt` and `setup.py`.

The library imports the standard-library `fcntl` module, so it works on Unix-like systems (Linux, macOS) and not on Windows.

## API Reference

```python
from queue_file import QueueFile
```

### `QueueFile(filename, max_size, timeout)`

```python
QueueFile(
    filename: str = "/dev/shm/queue_file.jsonl",
    max_size: int = 1000000,
    timeout: float = 5.0,
)
```

| Parameter  | Default                       | Meaning |
|------------|-------------------------------|---------|
| `filename` | `/dev/shm/queue_file.jsonl`   | Path of the queue file. `/dev/shm` is a memory-backed directory on Linux, so the default queue does not survive a reboot and the directory does not exist on macOS. Pass an explicit path for a persistent queue. |
| `max_size` | `1000000`                     | Maximum number of items the queue may hold. `enqueue` fails once this many lines are present. |
| `timeout`  | `5.0`                         | Seconds to wait for the file lock before giving up. The lock is retried every 0.1 seconds. |

The constructor creates an empty file if `filename` does not exist. It does not create parent directories.

### `enqueue(item) -> None`

Serializes `item` with `jsonpickle` and appends it as one line. Any picklable Python value works (strings, numbers, lists, dicts, and most class instances).

Raises `RuntimeError` (with the cause in the message) if the queue is full, the lock times out, or serialization fails.

```python
q = QueueFile("/tmp/q.jsonl", max_size=2)
q.enqueue("a")
q.enqueue("b")
try:
    q.enqueue("c")
except RuntimeError as e:
    print(e)   # Failed to enqueue item: Queue is full
```

### `dequeue() -> Optional[Any]`

Removes and returns the oldest item, or returns `None` if the queue is empty. The file is rewritten without its first line.

Raises `RuntimeError` if the lock times out or the stored line cannot be decoded.

```python
q = QueueFile("/tmp/q.jsonl")
q.enqueue({"id": 1})
print(q.dequeue())   # {'id': 1}
print(q.dequeue())   # None
```

Because an empty queue returns `None`, you cannot tell it apart from a stored `None` item.

### `size() -> int`

Returns the number of items currently in the file (the number of lines). Raises `TimeoutError` if the lock cannot be acquired within `timeout` seconds.

### `clear() -> None`

Empties the queue file. Raises `TimeoutError` if the lock cannot be acquired within `timeout` seconds.

### `listen(callback) -> None`

```python
listen(callback: Callable[[Any], None]) -> None
```

Runs forever: it calls `dequeue()` in a tight loop and passes each item that is truthy to `callback`. It never returns normally; stop it with an exception (for example `KeyboardInterrupt`) or run it in a daemon thread or separate process.

## Configuration

There are no environment variables or config files. All settings are the three constructor arguments in the table above.

The module calls `logging.basicConfig(level=logging.INFO)` when it is imported. It logs through the `queue_file.queue_file` logger; successful operations are logged at DEBUG level and lock errors at ERROR level.

## Common Patterns

### Producer and consumer in separate processes

Both sides open the same path.

```python
# producer.py
from queue_file import QueueFile

q = QueueFile("/tmp/jobs.jsonl")
for i in range(5):
    q.enqueue({"job_id": i})
```

```python
# consumer.py
import time
from queue_file import QueueFile

q = QueueFile("/tmp/jobs.jsonl")
while True:
    job = q.dequeue()
    if job is None:
        time.sleep(0.5)
        continue
    print("processing", job)
```

Polling with a sleep, as above, avoids the busy loop that `listen` performs.

### Background worker with `listen`

```python
import threading
from queue_file import QueueFile

q = QueueFile("/tmp/jobs.jsonl")

def handle(item):
    print("got", item)

threading.Thread(target=q.listen, args=(handle,), daemon=True).start()
q.enqueue("hello")
```

### Storing custom objects

```python
from dataclasses import dataclass
from queue_file import QueueFile

@dataclass
class Task:
    name: str
    retries: int = 0

q = QueueFile("/tmp/tasks.jsonl")
q.enqueue(Task("backup", 2))
print(q.dequeue())   # Task(name='backup', retries=2)
```

`jsonpickle` records the class path in the stored line, so the class must be importable when the item is dequeued.

### Cleaning up

```python
import os
from queue_file import QueueFile

q = QueueFile("/tmp/scratch.jsonl")
q.clear()
os.remove("/tmp/scratch.jsonl")
```

## Benchmarks

`benchmark.py` in the repository root enqueues and then dequeues N items for N in 100, 1000 and 10000, using files under `/dev/shm`, and prints elapsed time and throughput for each. Run it from the repository root with `python benchmark.py` (Linux only because of the `/dev/shm` paths).

Every `enqueue` counts all lines, and every `dequeue` rewrites the whole file, so cost grows with queue length. The project recommends staying under about 10,000 items.

## Troubleshooting

- `RuntimeError: Failed to enqueue item: Queue is full`: the file already holds `max_size` items. Dequeue some items, call `clear()`, or construct the queue with a larger `max_size`.
- `RuntimeError: Failed to enqueue item: Timeout waiting for file lock on <path>` (or the same for dequeue): another process held the lock for longer than `timeout`. Raise `timeout` in the constructor or shorten the work done by other holders. `size()` and `clear()` raise a bare `TimeoutError` with the same message.
- `FileNotFoundError` at construction: the parent directory of `filename` does not exist; the library only creates the file itself. The default `/dev/shm/...` path is missing on macOS, so pass your own path there.
- `RuntimeError: Failed to dequeue item: ...` with a decoding message: the first line of the file could not be decoded, for example because the class of a stored object is no longer importable.

## Known issues

- `listen` skips items that are falsy (`0`, `""`, `[]`, `{}`, `False`), silently discarding them, and it spins at full CPU speed when the queue is empty because it never sleeps.
- `dequeue` rewrites the file before it decodes the item, so if decoding fails the item is already removed and lost.
- `clear()` opens the file in write mode before it takes the lock, so the file is truncated even if the lock then times out.
- Decoding with `jsonpickle` can instantiate arbitrary classes, so never dequeue from a file that untrusted users can write to.
- `logging.basicConfig` is called at import time, which changes the root logger configuration of the host application.
