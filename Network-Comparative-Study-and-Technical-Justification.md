# Comparative Study and Technical Justification: Network Framework Selection

**Project:** R-Type  
**Module:** Network Protocol / Network Engine  
**Selected Technology:** Asio (Standalone)

## 1. Introduction

As part of the R-Type project development, a real-time multiplayer Shoot 'em up video game, the network layer is critical. It must ensure:

- **Minimal latency (Low latency)** for gameplay fluidity.
- **Perfect portability** (Windows/Linux/macOS).
- **Easy code maintenance**.

This study compares the selected solution, **Asio (Standalone)**, against industry standard alternatives: Boost.Asio, native implementation (Raw Sockets), and high-level libraries.

## 2. Asio (Standalone) vs. Boost.Asio

While sharing the same codebase and concepts (Proactor pattern), the distinction lies in integration and project impact.

| Criteria | Asio (Standalone) | Boost.Asio |
| :--- | :--- | :--- |
| **Dependencies** | **None** (Header-only or minimal). Does not require installing the complete Boost suite. | **Heavy**. Requires Boost libraries presence (often several GB to download/compile). |
| **Compilation Time** | **Fast**. | Often **slower** due to massive inclusion of Boost headers. |
| **C++ Standard** | Uses native features of **modern C++** (`std::future`, `std::thread`, `std::chrono`). | Often uses its own equivalents (`boost::system`, `boost::thread`) for backward compatibility with older compilers. |
| **Project Portability** | **Very high**. Easy to include as a Git submodule. | **Complex**. Each developer must have the correct Boost version installed. |

### Verdict

> For R-Type, **Asio** was chosen to lighten the repository and simplify CI/CD (Continuous Integration). We did not need other Boost features (Filesystem, Regex, etc.) which are now in the C++17/20 standard.

## 3. Asio vs. Raw Sockets (Poll, Select, Send, Recv)

Using native system calls (Berkeley Sockets API on Unix, Winsock on Windows) offers total control but presents major drawbacks for a student/independent project.

### 3.1. Portability Issue

- **Raw Sockets:** Requires `#ifdef _WIN32` everywhere. Error handling differs (`errno` vs `WSAGetLastError`). Winsock initialization (`WSAStartup`) is required on Windows.
- **Asio:** Completely abstracts the OS. The same code compiles and runs on Linux and Windows without modification.

### 3.2. Performance and Scalability (The poll trap)

Using `poll` or `select` is simple for 2 clients, but inefficient at scale or for high performance.

- **Raw (poll):** **O(N)** complexity. At each loop iteration, the system iterates through all file descriptors.
- **Asio (io_context):** Automatically uses the best mechanism available on the host OS:
    - `epoll` on Linux.
    - `kqueue` on macOS/BSD.
    - `IOCP` (I/O Completion Ports) on Windows.

This is the most performant method for handling non-blocking asynchronous I/O.

### 3.3. Asynchronism Management

Writing a non-blocking server with raw sockets requires manually managing complex state machines to know if a message is partially sent or received.

**Comparative Example (Pseudo-code):**

*Raw Sockets Approach (Complex):*

```cpp
// Requires an infinite loop, manual partial buffer management, 
// signal handling, and constant checking of EWOULDBLOCK / EAGAIN.
if (send(fd, buf, len, 0) == -1) {
    if (errno == EAGAIN) { /* Retry later... but when? */ }
}
```

*Asio Approach (Smooth):*

```cpp
// We launch the operation and provide a lambda that will be called when done.
socket.async_send(buffer(data), [](error_code ec, size_t length) {
    if (!ec) { /* Success, proceed to next step */ }
});
```

### Verdict

> Reimplementing a performant event loop (epoll/IOCP) would take weeks. Asio provides this infrastructure "out of the box" with proven robustness.

## 4. Asio vs. High-Level (ZeroMQ, gRPC, ENet)

Why not use a library that does "everything"?

- **ZeroMQ / gRPC:** Too high-level. They often impose a message format or paradigm (Request/Reply) that doesn't necessarily fit with the fast game loop of an R-Type (often based on raw UDP or a lightweight binary protocol).
- **ENet:** Excellent for reliable UDP, but imposes its own structure.
- **Asio:** Is a **Transport** library. It leaves us free to design our own binary protocol (header + body) optimized for the game (custom binary serialization), while handling low-level network complexity.

## 5. Conclusion

The choice of **Asio (Standalone)** for the R-Type project is justified by:

1. **Development efficiency:** No reinventing the wheel on cross-platform socket management.
2. **Performance:** Native use of epoll/IOCP without additional effort.
3. **Lightweight:** No heavy Boost dependency, fast compilation and modern C++ integration.
4. **Architecture:** Enables a clean implementation of the Asynchronous (non-blocking) model, essential to prevent freezing the game server when a client has an unstable connection.

> This technology choice allows us to focus on the game protocol logic (R-Type) rather than OS implementation details.