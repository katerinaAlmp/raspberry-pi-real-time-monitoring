# Raspberry Pi Real-Time Monitoring System

A multithreaded embedded data acquisition and monitoring system
implemented in C and deployed on a Raspberry Pi.

The application processes live data from the Bluesky Jetstream
WebSocket stream using a producer-consumer architecture, while
independently monitoring timing accuracy, CPU utilization and
circular buffer occupancy.

The system was evaluated through a continuous 24-hour experiment
on physical hardware, processing over 3.72 million messages.

## Key Features

- Multithreaded architecture using POSIX threads (Pthreads).
- Live data acquisition through WebSocket over TLS.
- Producer-consumer architecture with a fixed-size circular buffer.
- Thread synchronization using mutexes and condition variables.
- JSON parsing and event classification using cJSON.
- Automatic reconnection after network failures.
- High-precision periodic monitoring using absolute-time scheduling.
- ARM cross-compilation and deployment on Raspberry Pi.

## System Architecture

```mermaid
flowchart TD
    A["Bluesky Jetstream"] -->|"WebSocket / TLS"| B

    subgraph RPI["Raspberry Pi - Linux"]
        B["Producer Thread"]
        C["Circular Buffer<br/>64 messages"]
        D["Consumer Thread<br/>JSON Parsing & Classification"]
        E["Monitor Thread<br/>1-second Sampling Period"]
        F["CPU Statistics<br/>/proc/stat"]

        B -->|"Enqueue"| C
        C -->|"Dequeue"| D
        C -.->|"Buffer Occupancy"| E
        D -.->|"Message Counters"| E
        F --> E
    end

    E --> G["Performance Log"]
    G --> H["Python Performance Analysis"]

    style A fill:#e8eef5,stroke:#64748b,color:#111827
    style B fill:#dbeafe,stroke:#2563eb,color:#111827
    style C fill:#fef3c7,stroke:#d97706,color:#111827
    style D fill:#dbeafe,stroke:#2563eb,color:#111827
    style E fill:#dcfce7,stroke:#16a34a,color:#111827
    style F fill:#f1f5f9,stroke:#64748b,color:#111827
    style G fill:#f1f5f9,stroke:#64748b,color:#111827
    style H fill:#ede9fe,stroke:#7c3aed,color:#111827
```

The application consists of three concurrent threads:

| Thread | Responsibility |
|---|---|
| Producer | Receives live WebSocket messages and inserts them into the circular buffer. |
| Consumer | Retrieves JSON messages, parses their content and classifies events. |
| Monitor | Periodically records CPU utilization, buffer occupancy, message counters and timing information. |

The producer and consumer communicate through a statically allocated
64-slot circular buffer, protected by a mutex and a condition variable.

The monitoring thread uses `clock_nanosleep()` with
`CLOCK_MONOTONIC` and `TIMER_ABSTIME` to reduce cumulative
scheduling drift.

## Experimental Results

The system was evaluated during a continuous 24-hour experiment
on Raspberry Pi hardware using live network traffic.

### Performance Metrics

| Metric | Result |
|---|---:|
| Test duration | **24 hours** |
| Total classified messages | **3,722,259** |
| Average message rate | 43.08 messages/s |
| Maximum measured message rate | 442.02 messages/s |
| Average CPU utilization | 8.92% |
| Maximum CPU utilization | 100% |
| Average buffer occupancy | 0.03% |
| Maximum sampled buffer occupancy | 31.25% |
| Mean absolute sampling jitter | **0.0728 ms** |
| Maximum absolute sampling jitter | 17.1537 ms |
| CPU-message rate correlation | 0.6793 |

### Reliability Metrics

| Metric | Result |
|---|---:|
| Monitoring samples | **86,400** |
| Missing monitoring samples | 0 |
| Timing gaps (>1.5 s) | 0 |
| Duplicate samples | 0 |
| Dropped messages | 153 |
| JSON parsing errors | 83 |
| Application crashes | 0 |

The recorded results demonstrate low average resource utilization,
accurate periodic monitoring and stable long-term operation.

Although no monitoring samples were missed, a small number of
messages were dropped during the experiment. Periodic buffer
measurements do not capture every transient queue state.

### Timing Performance

![Sampling jitter](plots/jitter_plot.png)

The mean absolute sampling jitter remained below 0.1 ms during
the recorded experiment.

The measured jitter describes monitoring interval accuracy,
rather than end-to-end message processing latency. The system
does not establish formal hard real-time guarantees.

Additional plots and detailed experimental analysis are available
in the technical report.

## Repository Structure

```text
raspberry-pi-real-time-monitoring/
├── src/                    # C source files
├── include/                # Header files
├── data/                   # Experimental measurements
├── scripts/                # Python performance analysis
├── plots/                  # Performance figures
├── docs/                   # Technical documentation
│   └── report.pdf
├── .gitignore
├── Makefile
├── requirements.txt
└── README.md
```

## Build and Deployment

### Requirements

- Raspberry Pi running Linux
- ARM GNU cross-compiler (`arm-linux-gnueabihf-gcc`)
- POSIX Threads
- libwebsockets
- cJSON
- Mbed TLS

The Makefile assumes that the cross-compiled ARM dependencies
are available under `$HOME/rpi_deps`.

Adjust the compiler flags and dependency paths if required
by the target hardware.

Compile the application:

```bash
make
```

Transfer the generated executable to the Raspberry Pi and run:

```bash
./embedded_projects_pi
```

An active internet connection is required to receive live
WebSocket messages.

New experimental measurements are written to `metrics_log.txt`
in the working directory.

## Reproducing the Performance Analysis

The original 24-hour experimental measurements are available in
[data/metrics_log.txt](data/metrics_log.txt).

The performance analysis can be reproduced independently,
without Raspberry Pi hardware.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 scripts/plot_results.py
```

The script generates the performance figures in the `plots/`
directory and prints summary statistics in the terminal.

The reliability counters reported in the technical report
were obtained through additional experimental checks.

## Technologies

| Category | Technologies |
|---|---|
| Programming Languages | C, Python |
| Hardware & OS | Raspberry Pi, Linux |
| Concurrent Programming | Pthreads, Mutexes, Condition Variables |
| Real-Time Scheduling | POSIX Timers, CLOCK_MONOTONIC |
| Networking | WebSocket, TLS, libwebsockets |
| Data Processing | JSON, cJSON |
| Build & Deployment | GNU Make, ARM GCC, Cross-compilation |
| Performance Analysis | NumPy, Matplotlib |

## Documentation

- [Technical report (PDF, in Greek)](docs/report.pdf)
- [Experimental data](data/metrics_log.txt)
- [Sampling jitter](plots/jitter_plot.png)
- [Message rate and buffer occupancy](plots/load_buffer_plot.png)
- [CPU utilization analysis](plots/cpu_plot.png)

## Academic Context

Developed as part of the Real-Time Embedded Systems course
at the Department of Electrical and Computer Engineering,
Aristotle University of Thessaloniki (AUTH), 2026.