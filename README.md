# Atahan Demirer

Computer Engineering student interested in **backend engineering, systems programming, and networking**.

I mostly work with **Go, C, C++, and Rust**, building things to understand what happens beneath the abstractions: sockets, protocols, concurrency, memory management, and runtime behavior. I enjoy small, focused implementations as much as larger backend projects.

## Selected projects

### On the App Store

- **[Halt and Catch the Spy](https://apps.apple.com/app/halt-and-catch-the-spy/id6801792569)** — Social deduction party game for iOS, built with React Native: gesture-driven card reveals, in-app purchases, and offline-first state. Published on the App Store, the source is private.

### On the web

- **[asciiflora](https://asciiflora.com)** — Free web studio for animated ASCII art: flowers, butterflies and cards drawn with your own words, exported as MP4 or shared as a link. A Python engine, compiled to JavaScript, draws in the browser, and an MCP server lets AI assistants make pieces too. Built with substantial AI assistance. [Source on GitHub](https://github.com/M1ralai/asciiflora), free for noncommercial use with credit.

### Go packages

- **[relay](https://github.com/M1ralai/relay)** — Topic-based pub/sub server in C, [published as a Go package](https://pkg.go.dev/github.com/M1ralai/relay). I wrote the first version by hand, then extended it with substantial AI assistance: worker threads, at-least-once delivery, persistence, and CI on Linux, macOS and Windows.
- **[trexec](https://github.com/M1ralai/trexec)** — [Go package](https://pkg.go.dev/github.com/M1ralai/trexec) that runs a command and stops the processes it started, not only the first one, on Linux, macOS and Windows. Built with substantial AI assistance.

### Backend and networking

- **notly** — Modular Go backend with PostgreSQL, authentication, WebSockets, Google Calendar OAuth, and observability. The app is coming soon, the source is private.
- **[multiplayer-snake](https://github.com/M1ralai/multiplayer-snake)** — C++20 peer-to-peer networking prototype with UDP communication and a tick-based simulation.

### Low-level work in C

- **[http](https://github.com/M1ralai/http)** — Experimental HTTP/1.1 server in C, exploring non-blocking I/O, event loops, request parsing, routing, and middleware.
- **[http-workers](https://github.com/M1ralai/http-workers)** — Multithreaded TCP server in C, built from the primitives up: a pthread worker pool fed by my own Go-style bounded channel, with mutexes, condition variables and backpressure when the queue is full. HTTP parsing and responses come next.
- **[channel](https://github.com/M1ralai/channel)** — Bounded channel experiment in C using a circular buffer, mutex, and condition variables.
- **[dynamic-array](https://github.com/M1ralai/dynamic-array)** — Generic dynamic array with configurable capacity growth.
- **[arena-allocator](https://github.com/M1ralai/arena-allocator)** — Fixed-size-block arena allocator exploring bump allocation, alignment, and bulk memory management.
- **[chip-8](https://github.com/M1ralai/chip-8)** — Terminal-based CHIP-8 interpreter written in C, implementing instruction decoding, register and stack operations, sprite rendering, keyboard input, and CPU/timer scheduling without external graphics libraries.

These are **learning projects**, not claims of production-ready libraries. I prefer understanding a small implementation end to end over adding features just to make it look more impressive.

## Currently exploring

- Go runtime internals, scheduling, and concurrency
- Memory management and small reusable components in C
- Networking protocols and server architecture
- The trade-offs between writing systems from scratch and using existing abstractions

I learn best by building, breaking, debugging, and revisiting things.
