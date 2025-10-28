# openpilot Codebase Analysis

## What is openpilot?

**openpilot is an open-source operating system for robotics** that currently upgrades the driver assistance system in 300+ supported cars. It's developed by comma.ai and provides advanced driver assistance features including:

- **Adaptive Cruise Control (ACC)** - speed and following distance control
- **Automated Lane Centering (ALC)** - steering control to keep the car centered in the lane
- **Forward Collision Warning (FCW)** - alerts for potential collisions
- **Lane Departure Warning (LDW)** - alerts when drifting out of lane
- **Driver Monitoring (DM)** - camera-based alerting for distracted/drowsy drivers

---

## Architecture & Main Components

### 1. Core System (`system/`)
- **`manager/`** - Orchestrates all processes, manages lifecycle of the entire openpilot system
- **`camerad/`** - Camera daemon that captures video from multiple cameras (road, driver, wide-angle)
- **`loggerd/`** - Logging system that records all sensor data, CAN messages, and system state
- **`updated/`** - Over-the-air update system
- **`athena/`** - Cloud connectivity for data upload and remote management
- **`sensord/`** - Manages IMU, GPS, and other sensor inputs
- **`hardware/`** - Hardware abstraction layer for different devices (comma 3X, PC, etc.)

### 2. Self-Driving Logic (`selfdrive/`)

#### `modeld/` (Vision Model)
- Runs **deep learning models** using **tinygrad** (their custom ML framework)
- Processes camera images at 20 Hz
- Outputs:
  - Lane lines and road edges
  - Lead vehicle detection and tracking
  - Path prediction
  - Desired curvature and acceleration
- Uses two models:
  - Vision model: processes camera images
  - Policy model: outputs driving actions

#### `controls/` (Control System)
- **`controlsd.py`** - Main control daemon that:
  - Receives model predictions
  - Implements lateral (steering) control via PID/Torque controllers
  - Implements longitudinal (gas/brake) control
  - Sends actuation commands to the car
- **Lateral controllers**:
  - `LatControlPID` - PID-based steering
  - `LatControlTorque` - Torque-based steering (most common)
  - `LatControlAngle` - Angle-based steering
- **`LongControl`** - Manages acceleration/braking

#### `locationd/` (Localization)
- Fuses GPS, IMU, and vision to determine precise vehicle position
- Runs sensor fusion with Kalman filters
- Provides calibrated pose (position + orientation)

#### `monitoring/` (Driver Monitoring)
- Analyzes driver-facing camera
- Detects distraction and drowsiness
- Enforces safety by disengaging if driver not paying attention

#### `car/` (Vehicle Interfaces)
- Contained in the **opendbc** submodule
- Vehicle-specific code for 300+ car models
- Parses CAN messages from the car
- Sends control commands via CAN

### 3. Hardware Interface (`panda/` submodule)

**panda** is the critical safety hardware component:
- **STM32H725 microcontroller** running custom firmware
- Connects to the car's **CAN bus**
- **Safety model enforcement**:
  - Validates all control commands
  - Blocks unsafe commands
  - Enforces safety limits per car model
  - Written in C with MISRA C:2012 compliance
- Provides USB/SPI interface to openpilot software
- Supports CAN and CAN FD protocols

### 4. CAN Database (`opendbc/` submodule)

**opendbc** provides the car interface layer:
- **DBC files** - Define CAN message formats for each car
- **Car interfaces** - Parse car state and build control messages
- **Safety models** - Firmware-level safety for each car (runs on panda)
- **Fingerprinting** - Automatically identify car model via ECU firmware versions
- Car-specific implementations:
  - `carstate.py` - Parses car's CAN messages
  - `carcontroller.py` - Builds CAN control messages
  - `interface.py` - High-level car interface
  - `values.py` - Supported car variants

### 5. Communication (`cereal/`)

**cereal** is the messaging system:
- Uses **Cap'n Proto** for serialized messages
- Defines all message types in `.capnp` files:
  - `car.capnp` - Car state and control messages
  - `log.capnp` - Logging messages
  - Custom message types
- **PubSub messaging** via **msgq** (message queue submodule)
- Services run at different frequencies (defined in `services.py`):
  - Model: 20 Hz
  - Controls: 100 Hz
  - CAN: 100 Hz
  - GPS: 10 Hz

### 6. Machine Learning (`tinygrad/` submodule)

**tinygrad** is comma.ai's custom ML framework:
- Lightweight deep learning library
- Optimized for embedded inference
- Supports Qualcomm GPU acceleration
- Runs the vision and policy models

### 7. Supporting Libraries

- **`rednose/`** - Kalman filter implementation for sensor fusion
- **`msgq/`** - High-performance message queue
- **`teleoprtc/`** - WebRTC for remote teleoperation

---

## How It Works (Data Flow)

```
1. SENSORS → camerad, sensord, pandad
   ↓
2. Camera frames + CAN data → modeld (ML inference)
   ↓
3. Model predictions → controlsd
   ↓
4. Controls compute steering/accel → panda (safety check)
   ↓
5. Panda → CAN bus → Car actuators (steering, gas, brake)

   (Everything logged by loggerd and uploaded via athena)
```

---

## Safety Architecture

Multi-layered safety:
1. **Model level** - Trained on safe driving data
2. **Controls level** - Sanity checks on commands
3. **Panda firmware** - **Hard real-time safety enforcement**
   - Cannot be bypassed
   - Validates every command
   - Car-specific limits
4. **Driver monitoring** - Ensures driver attention
5. **ISO 26262 compliance** - Functional safety standard

---

## Key Technologies

- **Languages**: Python (high-level), C/C++ (performance-critical), Cap'n Proto (messaging)
- **Build system**: SCons
- **ML framework**: tinygrad (custom)
- **Hardware**: Qualcomm Snapdragon (comma 3X device), STM32 (panda)
- **Communication**: CAN bus, ZMQ-based messaging
- **Testing**: Extensive CI/CD, hardware-in-the-loop tests, software-in-the-loop simulations

---

## Deployment

- Runs on the **comma 3X** device (custom Android-based hardware)
- Connects to car via **car harness** (intercepts ADAS CAN messages)
- Uses **panda** for CAN interface
- Cloud-connected for updates and data logging

---

## Summary

openpilot is a sophisticated robotics system that enhances existing car ADAS with better vision models and control algorithms. It uses deep learning for perception, advanced control theory for actuation, and hardware-enforced safety to provide a safer and more capable driving assistance system.
