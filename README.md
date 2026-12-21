# Ctrlith

**English** | [日本語](README.ja.md)

![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus)
![Status](https://img.shields.io/badge/status-early%20development-orange)

**A lightweight, hardware-independent C++20 robotics control library for embedded systems and desktop applications.**

Ctrlith aims to provide reusable robotics algorithms through a consistent, modern C++ interface, bridging the gap between desktop prototyping and embedded deployment.

> [!NOTE]
> Ctrlith is in early development. The features and interfaces described below are planned and may change. No stable release is available yet.

## Design principles

- **Modern C++20** — expressive, type-safe interfaces using concepts and templates where appropriate.
- **Hardware independence** — a core library without dependencies on a specific OS, HAL, or robotics middleware.
- **Embedded-friendly** — avoid dynamic memory allocation in real-time control paths.
- **Modularity** — use individual algorithms without importing an entire robotics framework.
- **Explicit timing** — make sampling intervals and controller state explicit.
- **Testability** — accompany algorithms with numerical tests, documentation, and examples.

## Planned modules

| Module | Scope |
| --- | --- |
| `control` | PID, feedforward, LQR, MPC |
| `kinematics` | Differential drive, omni-wheel, mecanum, swerve |
| `trajectory` | Trapezoidal and S-curve profiles, interpolation |
| `estimation` | Odometry, Kalman filters, EKF |
| `filter` | Low-pass, high-pass, moving average filters |
| `geometry` | Poses, coordinate transformations, rotations |
| `dynamics` | State-space models and robot dynamics |
| `simulation` | Numerical integration and system simulation |

## Proposed API

The following example illustrates the intended API. It is not yet available for compilation.

```cpp
#include <ctrlith/control/pid.hpp>

ctrlith::PID<float> pid({
    .kp = 1.0f,
    .ki = 0.1f,
    .kd = 0.01f
});

// Called periodically by the application.
float control_step(float target, float measurement, float dt_seconds)
{
    return pid.update(target, measurement, dt_seconds);
}
```

## Target platforms

- Desktop: Linux and Windows
- Embedded: STM32 and ESP32 with compatible C++20 toolchains

Platform support is a development goal, not a verified compatibility guarantee.

## Roadmap

- [ ] Establish the CMake build system, test infrastructure, and CI.
- [ ] Implement PID control, output limits, and anti-windup.
- [ ] Implement basic signal filters.
- [ ] Add mobile robot kinematics.
- [ ] Add trajectory generation.
- [ ] Explore Python bindings for simulation and prototyping.
- [ ] Add state estimation and modern control algorithms.
- [ ] Validate algorithms on embedded hardware.

## Getting started

The library is not yet ready for installation. To follow development, clone the repository:

```sh
git clone https://github.com/Maca-nuts/ctrlith.git
cd ctrlith
```

Build and usage instructions will be added as the first implementation becomes available.

## Contributing

Ideas, bug reports, and discussions about algorithm design are welcome. For substantial changes, please open an issue before submitting a pull request.

## License

See the repository's license information. The intended license is MIT.
