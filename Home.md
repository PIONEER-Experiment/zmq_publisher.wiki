
# ZeroMQ Publisher Framework

This project provides a modular framework for **publishing structured data over ZeroMQ**.
It is designed for use in physics DAQ/nearline environments but can also be used as a general-purpose data publishing pipeline.

The framework manages:

* **Processors**: Units of logic that generate or transform data.
* **Data Channels**: Named channels that manage processor execution and event buffering.
* **Transmitters**: ZeroMQ publishers that send channel outputs to subscribers.
* **Buffers**: Circular data stores that control memory growth and enable serialization.
* **Configuration**: JSON-based setup for flexible runtime control.
* **Integration with MIDAS**: Optional support for reading MIDAS events and ODB parameters.

---

## Architecture Overview

```
          +--------------------+
          |   Config (JSON)    |
          +--------------------+
                     |
                     v
         +------------------------+
         | DataChannelManager      |
         +------------------------+
           |         |         |
           v         v         v
     +---------+ +---------+ +---------+
     | Channel | | Channel | | Channel |
     +---------+ +---------+ +---------+
          |           |           |
      +--------+   +--------+   +--------+
      |Buffer  |   |Buffer  |   |Buffer  |
      +--------+   +--------+   +--------+
          |           |           |
      +----------+ +----------+ +----------+
      |Processor | |Processor | |Processor |
      +----------+ +----------+ +----------+
                     |
                     v
              +--------------+
              | Transmitter  |
              +--------------+
```

* **Processors** (e.g., `CommandProcessor`, `MidasEventProcessor`, `MidasOdbProcessor`) generate outputs.
* **DataChannelProcessesManager** executes processors and stores their outputs in a **DataBuffer**.
* **DataChannel** manages publish cadence, event limits, and flow control.
* **DataTransmitterManager** binds ZeroMQ sockets and pushes channel outputs to subscribers.
* **SignalHandler** ensures safe shutdown.
* **LoggerConfig** centralizes logging via `spdlog`.

---

## Key Components

### Processors

Derived from `GeneralProcessor`. Implement:

* `getProcessedOutput()` → returns serialized data (vector of strings).
* `isReadyToProcess()` → decides execution readiness.
* Examples:

  * `CommandProcessor`: runs shell commands, publishes results.
  * `MidasEventProcessor`: streams MIDAS TMEvents into a pipeline.
  * `MidasOdbProcessor`: queries MIDAS ODB and publishes JSON snapshots.

### Data Buffers

* Implemented by `DataBuffer<T>`.
* Circular buffer with bounded size (avoids unbounded memory growth).
* Supports JSON serialization.

### Data Channels

* Encapsulate publishing state.
* Configure via `config.json`:

  * Events per batch
  * Breaks and ignored cycles
  * ZeroMQ address
* Each channel owns a **DataChannelProcessesManager** (processors + buffer).

### Transmitters

* ZeroMQ publishers bound to `tcp://` or `ipc://` addresses.
* Managed by singleton `DataTransmitterManager`.

### Configuration

Managed by `JsonManager`:

* Loads and parses `config.json`.
* Supports environment variable substitution (`$VAR`).
* Example block:

```json
"data-channels": {
  "example-channel": {
    "enabled": true,
    "zmq-address": "tcp://127.0.0.1:5555",
    "publishes-per-batch": 1,
    "processors": [
      { "processor": "CommandProcessor", "period-ms": 1000, "command": "uptime" }
    ]
  }
}
```

### Logging

* Configurable via JSON.
* Uses `spdlog` (console + file sinks).
* Verbosity levels: warn / info / debug.

---

## MIDAS Integration

See the [MIDAS Integration wiki page](./MIDAS-Integration.md) for details.

---

