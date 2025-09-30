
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

This application is **single threaded**. Thus, operations for each channel are scheduled.

<img width="2017" height="1367" alt="mermaid-diagram-2025-09-30-025419" src="https://github.com/user-attachments/assets/4385e437-ced5-4ae3-9fc0-990ba5cf6ca6" />

* **DataChannelManager**

  * Top-level coordinator.
  * Owns and manages multiple `DataChannel` instances.
  * Schedules operations for each channel.

* **DataChannel**

  * Represents one logical data stream.
  * Owns its own processors (`DataChannelProcessesManager`) and a buffer (`DataBuffer`).
  * Publishes serialized messages to its `DataTransmitter`.

* **DataChannelProcessesManager**

  * Internal manager for all processors attached to a channel.
  * Coordinates multiple `GeneralProcessor` instances.
  * Defines how data flows through processors before reaching the buffer.

* **GeneralProcessor**

  * Abstract processing unit.
  * Takes input (raw events, packets, etc.) and produces serialized output.
  * Plug-in style: different processors implement different transformations.

* **DataBuffer**

  * Temporary storage for serialized output produced by processors.
  * Provides messages back to the `DataChannel`.
  * Ensures decoupling between processing and publishing. I.e. this allows publishing and processing to occur on different schedules.

* **DataTransmitter**

  * Encapsulates a PUB socket used to publish messages.
  * Created and configured by the `DataTransmitterManager`.
  * Receives messages from the channel and forwards to ZMQ.

* **DataTransmitterManager**

  * Factory/registry for `DataTransmitter` instances.
  * Responsible for setting up ZMQ sockets, endpoints, and publishing rules.

* **ZMQ Socket**

  * The actual ZeroMQ PUB socket.
  * Owned by `DataTransmitter`.
  * Broadcasts serialized messages to all subscribers.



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

* Configured entirely via JSON.
* Implemented using **spdlog** with both console and rolling file sinks.
* Key fields in the example:

  * **name**: logger identifier (`Midas_Publisher_Logger`).
  * **level**: minimum severity (`trace`, `debug`, `info`, `warn`, `error`).
  * **pattern**: output format string (`[%Y-%m-%d %H:%M:%S.%e] [%n] [%^%l%$] %v`).
  * **console**: toggle console logging, with optional ANSI colors.


## MIDAS Integration

See the [MIDAS Integration wiki page](./MIDAS-Integration.md) for details.

---

