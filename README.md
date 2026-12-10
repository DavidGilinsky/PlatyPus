# PlatyPus

A faceted, hierarchical, state-based, clustered platform monitoring system.
That was the plan in October 2017, anyway. What is on the `master` branch is
the first evening's scaffolding: a C++11 daemon skeleton with signal handling
and a forking TCP listener, before any monitoring logic was written.

It is published as-is, as a historical snapshot. There is no roadmap.

## What the code does

The program registers handlers for 11 POSIX signals, starts a TCP listener
on a detached thread, prints the thread id, and then spins in an empty loop
forever. That is the whole of `main()`.

The listener (`tcp_listener.cpp`) is the classic Beej's Guide server shape:

1. `getaddrinfo` with `AI_PASSIVE` and `AF_UNSPEC`, so it binds IPv4 or
   IPv6, whichever comes first.
2. Bind to port **3490** with `SO_REUSEADDR`, listen with a backlog of 10.
3. Install a `SIGCHLD` handler that reaps children with `waitpid`.
4. On each accepted connection, `fork()`. The child closes the listening
   socket, starts a detached thread running `connection_handler`, and then
   spins in its own empty loop. The parent closes its copy of the
   connection and goes back to `accept()`.

`connection_handler` is an echo loop: whatever bytes arrive are written back
to the client until the peer disconnects, at which point the child process
exits. So the only observable behavior is that `nc localhost 3490` echoes
what you type.

The signal handler (`sig_handler.cpp`) catches HUP, INT, QUIT, ILL, ABRT,
FPE, KILL, SEGV, PIPE, ALRM and TERM through a single dispatcher that stores
the signal number in a global `sig_caught` and immediately zeroes it again.
Nothing reads it. Ctrl-C therefore does not stop the program; use `kill -9`
or close the terminal.

## Layout

| File | Purpose |
|---|---|
| `main.cpp` | Entry point: register signals, start the listener thread, spin. |
| `sig_handler.cpp` / `.h` | `register_signals()` and the per-signal stubs. |
| `tcp_listener.cpp` / `.h` | Fork-per-connection TCP echo server. Port and backlog are globals in the header. |
| `main.h` | Extern declarations shared across the three translation units. |
| `CMakeLists.txt` | Builds a single executable, links `pthread`. |
| `.idea/` | CLion project files from the day it was written. |

## Building

Requires CMake 3.9 or later and a C++11 compiler on Linux.

```sh
cmake -S . -B build
cmake --build build
./build/PlatyPus
```

**It does not compile on a current glibc.** `sig_handler.cpp` includes
`<bits/signum.h>`, a glibc-internal header that current glibc no longer
ships (2.39 on Ubuntu 24.04 has `signum-arch.h` and `signum-generic.h` in
its place). Replacing that include with `<csignal>` gets it building again
on Ubuntu 24.04 with GCC 13, with one format warning about printing a
`std::thread::id` through `%d`, and `nc localhost 3490` then echoes. The code is left exactly as committed in
2017; the fix is noted here rather than applied.

## Known rough edges

These are observations about the 2017 code, recorded so nobody mistakes the
skeleton for a design:

- The `switch` in `sig_handler()` has no `break` statements, so every case
  falls through to all the cases below it. Harmless today, since each stub
  does the same thing, but it is not intentional.
- `SIGKILL` cannot be caught. `register_signals()` asks anyway and will
  return 9 on every run; `main()` prints the failure and carries on.
- `connection_handler` echoes with `strlen()` on a buffer that is never
  NUL-terminated, so binary input or a 2000-byte message reads past what
  was received.
- Each connection costs a forked process *and* a detached thread *and* a
  busy loop that pins a core. Pick one... the fork alone would have done.
- `tcp_listener.h` defines its globals in the header, which works only
  because exactly one translation unit includes it.
- `tcp_listener.h` includes `<zconf.h>` (zlib's config header) for reasons
  that have not survived.

## Other branches

Everything above describes `master`. Work continued on three other branches
that were never merged back. Each builds on the one before it, so
`UDPBroadcast` is the furthest the design got. These notes come from reading
the code; none of the branches was built or run for this write-up. All three
include `<arm_neon.h>`, so they target ARM (a Raspberry Pi, going by the
sensor code) and will not compile on x86 as committed.

### `node_manager` (October and November 2017)

The first attempt at the "clustered" part of the name.

- A `platyNode` struct describes one machine in the cluster: id, name,
  address, alive and last-reached fields, sockets, and two health flags.
  `main()` allocates a fixed global array of 10 of them. The functions meant
  to add and delete nodes are empty stubs.
- A DS18B20 temperature sensor reader scans `/sys/bus/w1/devices` for 1-wire
  devices and returns the reading from the first one. The TCP handler still
  echoes, and now appends the temperature in degrees Celsius to each reply.
- `data_integrity.cpp` has a CRC-16 routine and `locks.h` declares two
  mutexes for the node array. Nothing calls either yet.

### `UDPBroadcast` (November 2017, with a small update in February 2021)

Nodes find each other on the local network. This is the only branch where
two running copies interact.

- At startup a node records itself in slot 0 of the array: the IPv4 address
  of a non-loopback interface that is up, and that machine's MAC address.
- Every 10 seconds it broadcasts a 14-byte UDP datagram to
  `255.255.255.255` port **1500**: the text `PlatyPus` followed by its 6-byte
  MAC address.
- A listener thread on the same port reads those datagrams. It recognizes
  its own broadcast by MAC address. Any other sender is stored, MAC and IP,
  in the first free slot, so a node can know up to 9 peers. The main loop
  prints the node count after each broadcast.
- The TCP handler stops echoing. It looks for messages that start with
  `PlatyNode` plus a MAC address and prints whether the sender is a known
  node. A comment lays out the intended message format (identifier, MAC,
  2-byte command, data), but no commands are implemented.
- `sensor_data.h` names the readings a node was meant to share: RPM, wheel
  and GPS speed, outside, cabin, water and transmission temperature, front
  and rear air pressure, and oil pressure, each tagged with the MAC of the
  node that measured it. These are type declarations only; no values are
  collected or sent.

The 2021 commit swaps `<bits/signum.h>` for `<signal.h>`, the same fix the
Building section describes for `master`, and adds ARM compiler flags to
`CMakeLists.txt`.

Rough edges specific to this branch:

- The broadcast length is computed with `strlen()` on a buffer with no
  terminator, so a MAC address containing a zero byte shortens the datagram.
- The TCP listener still forks per connection, and each child gets a copy of
  the node array as it stood at the fork. Nodes discovered later are unknown
  to connections that are already open.
- Nodes are never removed, and the alive and last-reached fields are never
  updated.

### `ObjectOriented` (May 2018)

The start of a rewrite into classes. It branches from `UDPBroadcast` as of
2017-11-25, so it lacks that branch's last two commits.

- It vendors the Catch single-header test framework (`catch.h`, 13,060
  lines, which is nearly all of the branch's size) and runs a Catch session
  at the top of `main()`. No test cases are defined.
- It adds an `osSignals` class meant to replace `sig_handler.cpp`. The
  definitions in `osSignals.cpp` do not match the declarations in
  `osSignals.h`, and a syntax check of that file with GCC fails, so the
  branch does not build. The commit message says "Starting to build
  osSignals class", which is where it stopped.

## License

GPL-3.0-or-later. See `LICENSE`.
