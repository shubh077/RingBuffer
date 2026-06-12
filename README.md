Shubham Madhukar Parkale

# Ring Buffer (Circular Buffer) in C

A lightweight, fixed-size ring buffer implementation in C, suitable for embedded systems and bare-metal applications. Supports FIFO byte-level data storage with overflow and underflow protection.

---

## Project Structure

```
Ring_buff.c       # Complete ring buffer implementation and demo main()
```

---

## Module Descriptions

| Function | Description |
|---|---|
| `RingBuffer_Init` | Initializes the ring buffer by resetting head, tail, and count to zero. |
| `RingBuffer_IsFull` | Returns non-zero if the buffer has reached its maximum capacity (`BUFFER_SIZE`). |
| `RingBuffer_IsEmpty` | Returns non-zero if the buffer contains no data. |
| `RingBuffer_Count` | Returns the current number of bytes stored in the buffer. |
| `RingBuffer_Write` | Writes one byte to the buffer at the head position; returns `-1` if full. |
| `RingBuffer_Read` | Reads one byte from the buffer at the tail position; returns `-1` if empty. |
| `main` | Demonstrates write/read cycles including full-buffer and empty-buffer edge cases. |

---

## Configuration

| Macro | Default | Description |
|---|---|---|
| `BUFFER_SIZE` | `8` | Size of the ring buffer in bytes. **Must be a power of 2.** |

---

## Build Instructions

### Prerequisites

- GCC (or any C99-compatible compiler)

### Compile

```bash
gcc -o ring_buff Ring_buff.c
```

### Run

```bash
./ring_buff
```

### Expected Output

```
[WRITE] 0x41 -> OK (count=1)
[WRITE] 0x42 -> OK (count=2)
...
[WRITE] 0x48 -> OK (count=8) FULL
[WRITE] 0x99 -> FAIL (buffer full)
[READ] -> 0x41 (count=7)
[READ] -> 0x42 (count=6)
[READ] -> 0x43 (count=5)
[WRITE] 0x49 -> OK (count=6)
[WRITE] 0x4A -> OK (count=7)
[WRITE] 0x4B -> OK (count=8)
[READ] -> 0x44 (count=7)
...
Buffer Empty
[READ] (empty) -> FAIL (buffer empty)
```

---

## Known Bug

There is a **syntax error** on the write increment line in `RingBuffer_Write`:

```c
// Buggy
:rb->count++;

// Fix
rb->count++;
```

Remove the leading colon (`:`) before compiling.

---

## Notes

- The wrap-around uses a bitmask (`& (BUFFER_SIZE - 1)`) for efficiency — this requires `BUFFER_SIZE` to be a power of 2 (e.g., 8, 16, 32).
- The implementation is **not thread-safe**. For use in ISR/task concurrent environments, guard read/write operations with a critical section or disable interrupts.
