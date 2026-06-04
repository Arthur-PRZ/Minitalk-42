# 📡 Minitalk

A 42 project implementing a small data exchange program using **UNIX signals**.

---

## Introduction

Minitalk is a client-server communication project.  
The **server** receives and displays messages sent by the **client** — using only `SIGUSR1` and `SIGUSR2` signals to transmit data **bit by bit**.

### Key Concepts

- **UNIX signals** — `SIGUSR1` and `SIGUSR2` used to transmit binary data
- **Bit manipulation** — encoding each character into 8 bits and sending them one by one
- **Signal handlers** — catching and processing signals with `sigaction`
- **PID** — using the server's process ID to send signals to the right process
- **Unicode support** — handling multibyte characters (bonus)

---

## Usage

### Compilation

```bash
make        # Compile server and client
make clean  # Remove object files
make fclean # Remove object files and binaries
make re     # Full recompilation
```

### Running

**Start the server first** — it will display its PID :

```bash
./server
> Server PID: 12345
```

**Then send a message from the client** using the server's PID :

```bash
./client 12345 "Hello World!"
```

> The server will display the message character by character as it receives the signals.

### Bonus — Unicode & Emojis

With the bonus, the client supports **Unicode characters** — including emojis.  
Since emojis are encoded on **multiple bytes** (up to 4), the client handles multibyte transmission automatically.

```bash
./client 12345 "Hello 🎉😁​"
```

> The server will correctly receive and display the full Unicode string, emojis included !

---

## Signals used

| Signal | Bit value | Description |
|---|---|---|
| `SIGUSR1` | `0` | Represents a 0 bit |
| `SIGUSR2` | `1` | Represents a 1 bit |

> Each character is encoded into **8 bits** and sent signal by signal.

---

## Author

Made by [Arthur-PRZ](https://github.com/Arthur-PRZ)
