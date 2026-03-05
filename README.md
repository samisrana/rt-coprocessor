
# rt-coprocessor
**Real-Time FPGA Coprocessor Subsystem for Jetson Orin + DE10-Nano**

A dual-Yocto, two-board subsystem where the DE10-Nano acts as a deterministic real-time coprocessor (timestamping, sensor conditioning, vision preprocessing, actuator I/O, safety supervisor) and the Jetson Orin Nano performs AI and orchestration. The boards communicate over Ethernet with a stable RPC API and binary message format.

# Overview

Modern edge systems combine multiple compute types:

| Compute Type | Platform |
|---|---|
| AI inference | GPU (Jetson Orin Nano) |
| High-level algorithms | CPU (Jetson Orin Nano) |
| Deterministic streaming compute | FPGA (DE10-Nano) |
| Real-time control I/O | FPGA (DE10-Nano) |

# System Architecture

Jetson Orin Nano (Yocto Linux + GPU)
- AI inference (TensorRT)
- Planning and control logic
- Networking and applications

Communicates via RPC over Ethernet with:

DE10-Nano (Yocto Linux on HPS)
- rtcpd daemon
- Operator management
- Telemetry and safety monitoring

Which controls:

FPGA Fabric
- Timebase and timestamping
- Stream ingest and ring buffers
- DSP operators (FIR, etc.)
- Vision preprocessing
- Actuator I/O and watchdog
- Performance counters

# Key Features

## Deterministic Data Plane
FPGA pipelines process sensor and vision data with predictable latency.

## Modular Operator Architecture
Hardware operators can be added for:

- DSP filtering
- Computer vision preprocessing
- Small linear algebra
- Control math
- Feature extraction

## Dual-Linux Architecture
Both boards run independent Yocto Linux builds, giving reproducible builds, a clean embedded deployment workflow, and straightforward driver and service integration.

## Stable RPC Interface
The Orin interacts with the DE10 via a versioned binary protocol.

# Example Workflows

## Computer Vision Pipeline

Camera
-> DE10 FPGA preprocessing
-> Jetson GPU inference
-> CPU tracking and decisions

## Robotics Pipeline

Sensors (IMU, encoders)
-> DE10 FPGA timestamp and filtering
-> Jetson SLAM and perception
-> Jetson planner
-> DE10 deterministic actuator output

## IoT Sensor Gateway

Sensor streams
-> DE10 filtering and feature extraction
-> Jetson AI anomaly detection
-> Cloud or dashboard

## Real-Time Control System

Plant state
-> DE10 small matrix math
-> Jetson control algorithm
-> DE10 actuator timing

# Repository Structure

```
rt-coprocessor/
├─ docs/
├─ protocol/
├─ de10/
│  ├─ daemon/
│  └─ yocto/
├─ orin/
│  ├─ runtime/
│  ├─ python/
│  └─ yocto/
├─ fpga/
│  ├─ quartus/
│  └─ scripts/
└─ common/
```

# Core Components

## FPGA Fabric

### Timebase
Global timestamp counter.

### Stream Ingest
Accepts sensor or pixel streams and attaches timestamps.

### Ring Buffers
Circular buffers for stream storage.

### DSP Operators
- FIR filter
- Decimator
- FFT (planned)

### Vision Preprocessing
- Colorspace conversion
- Normalization
- Resizing

### Actuator I/O
- PWM outputs
- Encoder capture
- Watchdog safety

### Performance Counters
Telemetry for profiling.

## DE10 Linux Daemon (rtcpd)

- Manage FPGA configuration
- Expose RPC server
- Read and write FPGA registers
- Move data between fabric buffers and network
- Enforce safety policies

## Jetson Runtime (librtcp)

```c
rtcp_connect("192.168.1.50");

rtcp_status status = rtcp_get_status();

rtcp_read_stream(stream_id, buffer, n);

rtcp_write_actuators(values, deadline);
```

Python bindings are also provided.

# Communication Protocol

Transport: TCP (UDP optional later)

Message header:

```c
typedef struct {
  uint32_t magic;
  uint16_t version;
  uint16_t msg_type;
  uint32_t payload_len;
  uint32_t request_id;
} rtcp_hdr_t;
```

Message types:

- HELLO
- STATUS
- TELEMETRY
- CONFIG
- STREAM_READ
- ACTUATOR_WRITE
- HEARTBEAT

# Build Instructions

## Build DE10 Yocto Image

```
cd de10/yocto
bitbake rtcp-image
```

## Build Jetson Yocto Image

```
cd orin/yocto
bitbake rtcp-image
```

## Build FPGA Bitstream

```
cd fpga/scripts
./build_quartus.sh
```

# Benchmarks

Metrics measured:

- End-to-end latency
- Jitter (p95, p99)
- Stream throughput
- FPGA resource utilization
- CPU load
- Dropped samples

# Future Extensions

Planned operators:

- FFT
- GEMV
- QR and Cholesky
- Compression
- Packet processing

Possible architecture expansion:

Jetson Orin
- PCIe FPGA accelerator (HPC workloads)
- DE10 real-time coprocessor

# License

MIT License
