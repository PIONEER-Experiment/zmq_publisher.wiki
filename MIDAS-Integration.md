
# MIDAS Integration

This project supports multiple build branches. If you don't want to use MIDAS, there exists a minimal branch:

* **`main` branch**: Full MIDAS integration (uses MIDAS libraries and ODB access).
* **[`minimal` branch](https://github.com/PIONEER-Experiment/zmq_publisher/tree/minimal)**: Stripped-down publisher with **no MIDAS dependency**. Useful for testing and uses cases without MIDAS.

---

## MIDAS Dependency

By default (`main` branch), the publisher depends on a working MIDAS installation. This includes:

* **MIDASSYS** environment variable pointing to your MIDAS installation root.
* MIDAS static libraries (`libmfe.a`, `libmidas.a`).
* MIDAS headers (`include/midas.h`, `mxml`, `midasio`, `mjson`).
* Runtime MIDAS services (experiment connection, buffer access, ODB access).

If `MIDASSYS` is not set at configure time, the build will fail.

### Example setup

```bash
export MIDASSYS=/path/to/midas/installation
```

You can also run the auto-detection helper:

```bash
cd scripts/environment
./detect_environment.sh
source .env
cd ../..
```

This script will:

* Try to locate a MIDAS installation (`MIDASSYS`).
* Optionally find an `exptab` file (`MIDAS_EXPTAB`, `MIDAS_EXPT_NAME`).
* List candidate paths for **ZeroMQ** and **cppzmq** (for manual setups if not using a system wide install).

---

## Processors with MIDAS Integration

On the **`main` branch**, two processor classes use MIDAS:

### `MidasEventProcessor`

* Connects to MIDAS via `MidasReceiver` (external class wrapping MIDAS API).
* Pulls TMEvents from buffers (`bm_open_buffer` / `bm_request_event`).
* Runs them through the configured analysis pipeline (`ConfigManager`, `Pipeline`).
* Handles run transitions:

  * Calls `setRunNumber()` on transition.
  * Clears pipeline data products (with optional tag exclusions).
* Fetches the run number directly from ODB (`/Runinfo/Run number`).

### `MidasOdbProcessor`

* Queries the MIDAS ODB at a configurable interval.
* Retrieves ODB JSON via `MidasReceiver::getOdb()`.
* Publishes serialized ODB data (compact JSON).

### `MidasReceiver` (external lib)

* Wraps MIDAS C API (`cm_connect_experiment`, `bm_open_buffer`, `cm_register_transition`, etc.).
* Manages worker thread, event/message/transition buffers.
* Provides C++ interface:

  * `getLatestEvents(n, since)`
  * `getLatestMessages(n, since)`
  * `getLatestTransitions(n, since)`
  * `getOdb(path)`

---

## Branch Without MIDAS (`[minimal](https://github.com/PIONEER-Experiment/zmq_publisher/tree/minimal)`)

The [`minimal`](https://github.com/PIONEER-Experiment/zmq_publisher/tree/minimal) branch removes all MIDAS integration:

* No `MidasReceiver`.
* No `MidasEventProcessor` or `MidasOdbProcessor`.
* Purely pipeline-driven data publishing, no dependency on MIDAS libraries or ODB.

This is useful when:

* Testing pipeline logic without a live MIDAS experiment.
* Building on systems without MIDAS installed.
* Cross-compiling where MIDAS libraries are not available.

---

## Choosing a Branch

* **Use `main` branch** if you are running inside a MIDAS environment (beam test, DAQ machine, nearline monitoring).
* **Use `minimal` branch** if you only need the publisher framework and don’t want to install or configure MIDAS.

---

## Configuration Example

Here’s an example `config.json` excerpt using MIDAS processors:

```json
"data-channels": {
  "midas-event-channel": {
    "enabled": true,
    "zmq-address": "tcp://127.0.0.1:5555",
    "processors": [
      {
        "processor": "MidasEventProcessor",
        "period-ms": 1,
        "midas_event_processor_config": {
          "clear-products-on-new-run": true,
          "tags_to_omit_from_clear": ["persistent", "keep_me"]
        },
        "midas_receiver_config": {
          "client-name": "MidasEventPublisher",
          "event-id": -1,
          "get-all": false,
          "buffer-size": 1000,
          "yield-timeout-ms": 1,
          "num-events-per-retrieval": 1
        },
        "pipeline_config": {
          "plugin_libraries": [
            "build/lib/libunpacker_data_products_core.so",
            "build/lib/libmidas_event_unpacker_plugin.so"
          ],
          "pipeline": [
            {
              "id": "to_json",
              "type": "MidasEventToJsonStage",
              "parameters": {},
              "next": []
            }
          ]
        }
      }
    ]
  },
  "odb-channel": {
    "enabled": true,
    "zmq-address": "tcp://127.0.0.1:5556",
    "processors": [
      {
        "processor": "MidasOdbProcessor",
        "period-ms": 10000,
        "midas_receiver_config": {
          "client-name": "MidasOdbPublisher",
          "yield-timeout-ms": 1
        }
      }
    ]
  }
}
```

---

## Explanation of `midas_receiver_config`

The `midas_receiver_config` object controls how the `MidasReceiver` connects to and retrieves data from MIDAS.

```json
"midas_receiver_config": {
  "client-name": "MidasEventPublisher",
  "event-id": -1,
  "get-all": false,
  "buffer-size": 1000,
  "yield-timeout-ms": 1,
  "num-events-per-retrieval": 1
}
```

### Settings

* **`client-name`**
  String name used when connecting to MIDAS as a client. Appears in MIDAS status and logs.
  *Default:* `"MidasEventProcessor"` (if not set).

* **`event-id`**
  Numeric filter for which event ID to subscribe to.
  *`-1`* means subscribe to **all events**.
  *Any non-negative value* means subscribe to only that event type.

* **`get-all`**
  Boolean flag controlling buffer retrieval mode:
  *`true`* → fetch all events (blocking read, may accumulate backlog).
  *`false`* → non-blocking read (skip if no event is available).

* **`buffer-size`**
  Maximum number of events/messages/transitions to keep in the local receiver buffer.
  Once full, the oldest entries are dropped.
  Prevents unbounded memory growth if events arrive faster than processing.

* **`yield-timeout-ms`**
  Timeout (in milliseconds) for each `cm_yield()` call inside MIDAS event loop.
  Controls how often the receiver thread wakes to check for events, messages, or transitions.
  Lower values = more responsive, higher CPU load.

* **`num-events-per-retrieval`**
  Maximum number of events to return to the processor on each polling cycle.
  Helps control processing batch size and latency.
  Typical value is `1` for real-time pipelines, larger values for batch processing.

---
