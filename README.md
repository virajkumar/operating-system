# operating-system

A minimal **OS API layer in C**: a small, self-contained interface that sits on top of POSIX, with a test program that uses it. *Work in progress.*

![C](https://img.shields.io/badge/C23-00599C?logo=c&logoColor=white)

## What's here

- **`osapi/`**: the API layer
  - Its own **file-descriptor table**, mapped onto POSIX descriptors.
  - **Typed error codes** (`ErrInit`, `ErrBadFD`, …) returned through a single `reterr` macro.
  - Explicit `public` / `private` visibility macros, so only the intended symbols are exported.
  - `init()`, `load(fd, byte)` and `store(fd)` primitives.
- **`command/`**: a small program that links against `osapi.o` and exercises it.

## Build

```bash
cd command
make            # builds ../osapi/osapi.o and command.com
./command.com
```

Requires a compiler with C23 support (`-std=c23`).

## License

MIT
