# QueueFile

QueueFile is a simple file-based FIFO queue for Python. Items are serialized with `jsonpickle` (one item per line) and access is synchronized with `fcntl` file locking. It is designed for simplicity rather than high throughput.

## Features

- File-based persistence (one `jsonpickle`-encoded line per item)
- File-locked operations (`fcntl.flock`) safe across threads and processes
- Configurable `max_size` limit and lock `timeout`
- Continuous polling helper via `listen(callback)`

## Installation

```bash
pip install queue-file
```

Or install from a local checkout:

```bash
pip install .
```

Requires Python 3.6+, `jsonpickle`, and a Unix-like OS (Linux or macOS, due to `fcntl`).

## Quick Start

```python
from queue_file import QueueFile

# Create a queue (defaults to /dev/shm/queue_file.jsonl)
q = QueueFile("/tmp/my_queue.jsonl", max_size=1000)

# Add items
q.enqueue("task1")
q.enqueue("task2")

# Get items
item = q.dequeue()  # Returns "task1"

# Check size
size = q.size()  # Returns 1

# Clear queue
q.clear()
```

See [USAGE.md](USAGE.md) for the full API reference, usage patterns, benchmarks, and caveats.

## Project Structure

- `src/queue_file/queue_file.py` — `QueueFile` implementation
- `src/queue_file/__init__.py` — package exports and metadata
- `tests/test_queue_file.py` — `unittest` test suite
- `benchmark.py` — enqueue/dequeue throughput benchmark (uses `/dev/shm`)
- `scripts/build.sh` — formatting, linting, testing, and packaging script

## Limitations

- Unix-like systems only (`fcntl` is not available on Windows)
- Not suitable for queues larger than ~10,000 items; every `enqueue` counts lines and every `dequeue` rewrites the file
