# MIMPI — MPI-like Message-Passing Library in C

MIMPI is my implementation of a small MPI-inspired message-passing runtime in C, developed as a Concurrent Programming coursework project at the Faculty of Mathematics, Informatics and Mechanics, University of Warsaw.

It includes a process launcher (`mimpirun`) and a communication library (`mimpi`) that allow multiple Unix processes to exchange messages, synchronize, and perform collective operations through a constrained pipe-like communication layer.

The original assignment specification is available in [`assignment.md`](assignment.md). A Polish version is available in [`assignment-polish.md`](assignment-polish.md).

## Highlights

- Implemented a Unix process launcher for running parallel programs.
- Built an MPI-like communication API with process ranks and world size.
- Implemented blocking point-to-point communication with source, tag, and size matching.
- Supported large messages, out-of-order delivery, and `MIMPI_ANY_TAG`.
- Added buffering of incoming messages to prevent channel clogging.
- Implemented collective operations: barrier, broadcast, and reduce.
- Added selected two-process deadlock detection for receive-wait cycles.
- Handled resource cleanup for file descriptors, memory, communication channels, and synchronization primitives.

## Main API

Runtime:

- `MIMPI_Init`
- `MIMPI_Finalize`
- `MIMPI_World_size`
- `MIMPI_World_rank`

Point-to-point communication:

- `MIMPI_Send`
- `MIMPI_Recv`

Collective communication:

- `MIMPI_Barrier`
- `MIMPI_Bcast`
- `MIMPI_Reduce`

## Communication model

Processes communicate through the provided `channel.h` abstraction, which behaves similarly to Unix pipes but may introduce additional latency. This makes the project closer to a distributed message-passing system than to ordinary local interprocess communication.

The implementation handles:

- partial reads and writes,
- bounded channel buffers,
- atomicity guarantees only up to a limited packet size,
- remote processes leaving the MIMPI block,
- blocking receive semantics,
- message filtering by source, tag, and size,
- internal messages used by the runtime itself.

## Build and test

Build the project:

```bash
make
```

Run local tests:

```bash
./test
```

Run tests with Valgrind:

```bash
VALGRIND=1 ./test
```

Run the public grading-style test suite:

```bash
./test_on_public_repo
```

Useful debugging command:

```bash
valgrind --track-origins=yes --track-fds=yes ./mimpirun 4 ./examples_build/hello
```

## Repository structure

```text
mimpirun.c              process launcher
mimpi.c                 MIMPI library implementation
mimpi.h                 public MIMPI API
mimpi_common.c          shared runtime utilities
mimpi_common.h          shared runtime declarations
channel.c               provided channel implementation
channel.h               provided channel API
examples/               example programs using MIMPI
tests/                  local test cases
Makefile                build and test automation
assignment.md           original assignment specification
assignment-polish.md    Polish version of the assignment specification
```

## Assignment context

This project was developed for the Concurrent Programming course at the Faculty of Mathematics, Informatics and Mechanics, University of Warsaw.

The original assignment required implementing a constrained MPI-like runtime in C, including a process launcher, point-to-point communication, collective communication, efficient group operations, large-message handling, message filtering, non-clogging channels, resource cleanup, and selected deadlock detection.

For the full specification, see:

- [`assignment.md`](assignment.md)
- [`assignment-polish.md`](assignment-polish.md)
