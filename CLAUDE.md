# Modbus RTU bridge

In Lumina Suite, read `../CLAUDE.md` first unless already loaded.

## Project Overview

TCP gateway providing multi-process access to Modbus RTU serial devices. Solves the "port already open" problem—multiple clients connect to `127.0.0.1:8888` instead of directly opening serial ports.

## Commands

```bash
# Start only if down
./start_modbus_server.sh

# Run tests with coverage
pytest --cov=. --cov-report=term tests/

# Run single test
pytest tests/test_lumina_logger.py::TestLuminaLogger::test_logger_initialization -v

# Manual test via telnet
telnet 127.0.0.1 8888
# Format: command_id:device_type:port:baudrate:command_hex:response_length[:timeout]
```

## Process Management

- Start only through `./start_modbus_server.sh`. It checks for an existing process and normally leaves it running. Use `--restart` only for an approved restart.
- The script activates the venv and opens lxterminal when available. With no display or no lxterminal it manages the `lumina-modbus` tmux session itself. Do not substitute systemd, detached shell commands or a second server.

## Architecture

```
TCP Clients → LuminaModbusServer → Command Queues (per port) → Raw Pyserial → Serial Ports
```

- **main.py**: TCP server with per-port threads; maintains serial connection pool (`serial_connections`) keyed by `[port][baudrate]`
- **examples/client/**: Production client templates—singleton client with async event-driven and synchronous APIs, plus high-level Modbus functions (`read_holding_registers`, `write_register`, etc.)
- **LuminaLogger.py**: Rotating log handler (5MB/file, 20MB total)

Protocol: `command_id:device_type:port:baudrate:hex:length[:timeout]\n` → `command_id:hex:timestamp\n`

The optional seventh field is the timeout in seconds. Six-field requests default to 5 s.

## Key Design Decisions

- **Raw pyserial instead of PyModbus**: PyModbus async operations couldn't be cancelled reliably, causing hangs on unresponsive sensors. Raw pyserial provides native timeout control.
- **No asyncio**: Purely synchronous I/O—simpler and more reliable timeouts
- **Manual CRC validation**: Server validates CRC on responses, drains buffer on mismatch
- **Fail fast** — Drain bad CRC frames. General retry policy belongs to clients. Preserve the narrow recovery paths for garbage frames and stale exceptions from another slave.
- **Port watchdog**: Detects frozen per-port serial threads (120s inactivity threshold). Recovers by closing serial connections, forcing the blocked `read()` to raise `SerialException`. Runs every 30s.
- **Write response validation** — For 0x05 and 0x06 the response can echo the request. 0x10 acknowledges the start address and register count. Check CRC, function and expected layout. Verify the actual hardware state separately.
- **Crash diagnostics**: Raw file I/O crash logger (bypasses LuminaLogger) captures full thread dumps and server state on unhandled exceptions. Log rotation protected with thread-safe locking.
- Server runs separately from client processes—communicate via TCP only
- Available ports hardcoded in `AVAILABLE_PORTS` constant

## Performance Considerations

Multiple sensors across different ports are polled frequently. The system is tuned so a slow or unresponsive sensor won't block readings on other ports:

- **Dynamic command spacing** — `calculate_min_command_spacing()` uses baud-aware gaps (200 ms at 9600 baud). Check per-device overrides in untracked `spacing_overrides.json` loaded at import.
- **Stale command skip**: Commands older than their timeout are skipped to prevent queue backlog
- **Per-port isolation**: Each port has its own thread and command queue—a hung sensor on one port cannot block sensors on other ports
- **Buffer drain on errors**: After CRC mismatch, stale bytes are drained to prevent contaminating next read
- **Client-specific timeouts**: Passed through from client, pyserial uses native timeout

## Known Hardware Considerations

RS-485 signal integrity affects reliability. Common issues seen:
- CRC errors from electrical noise or reflections
- `FF` bytes from missing bias resistors
- Echo patterns from missing termination resistors

Software handles these gracefully (fail fast, drain buffers), but hardware fixes improve success rate.
