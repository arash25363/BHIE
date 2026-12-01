BHIE

Begonia Hardware & Information Explorer

An Android system diagnostics and device analysis toolkit designed for the Xiaomi Redmi Note 8 Pro (begonia).

""Device" (https://img.shields.io/badge/Device-Redmi%20Note%208%20Pro-blue)" (https://github.com/arash25363/BHIE)
""Platform" (https://img.shields.io/badge/Platform-Android-green)" (https://www.android.com/)
""Architecture" (https://img.shields.io/badge/Architecture-ARM64-orange)" (https://developer.android.com/)
""Interface" (https://img.shields.io/badge/Interface-KernelSU%20WebUI-purple)" (https://kernelsu.org/)
""Status" (https://img.shields.io/badge/Status-In%20Development-yellow)" (https://github.com/arash25363/BHIE)

---

Overview

BHIE is an Android system diagnostics and device analysis project built specifically for the Xiaomi Redmi Note 8 Pro ("begonia").

Its purpose is to provide a clear, organized, and accessible view of hardware information, system resources, performance metrics, battery information, storage statistics, and diagnostic data.

BHIE is designed around a lightweight WebUI interface, with an emphasis on readable system information, modular architecture, and practical diagnostics.

The project aims to make low-level Android system information easier to understand without requiring users to manually inspect multiple system files and command-line outputs.

Project Goals

- Provide detailed hardware and system information.
- Monitor CPU and GPU activity.
- Display RAM and swap statistics.
- Collect and present temperature information.
- Analyze battery status and health-related data.
- Inspect storage usage and I/O statistics.
- Identify available system diagnostic interfaces.
- Provide structured diagnostic reports.
- Support exporting collected diagnostic information.
- Maintain a lightweight and organized user interface.

Target Device

Property| Specification
Device| Xiaomi Redmi Note 8 Pro
Codename| "begonia"
SoC| MediaTek Helio G90T
Platform| MediaTek MT6785
CPU Architecture| ARM64
GPU| Mali-G76 MC4
Display| 1080 × 2340
Android Support| Depends on the implemented build

BHIE is specifically developed for "begonia". Device identification should use the device codename as the primary compatibility check.

Interface

BHIE uses a KernelSU WebUI-oriented interface.

The planned interface is organized into the following sections:

Section| Purpose
Overview| General device and system information
CPU| Processor information and monitoring
GPU| Graphics processor information
RAM| Memory and swap statistics
Temperature| Available thermal sensor readings
Battery| Battery status and available health data
Storage| Filesystem and storage statistics
Analysis| System information analysis
Diagnostics| Diagnostic data collection
Export| Exporting diagnostic reports

Diagnostic Capabilities

The project focuses on collecting information from available Android kernel and system interfaces, including:

- "/proc"
- "/sys"
- "/sys/class"
- "/sys/devices"
- "/proc/meminfo"
- "/proc/stat"
- "/proc/diskstats"
- Battery sysfs interfaces
- Thermal interfaces
- GPU-related sysfs interfaces

Actual availability depends on the running kernel, ROM, permissions, and device configuration.

Design Principles

BHIE follows these principles:

1. Device-specific development: Prioritize Xiaomi Redmi Note 8 Pro compatibility.
2. Transparency: Clearly distinguish detected information from calculated or estimated values.
3. Lightweight operation: Avoid unnecessary background services.
4. Modularity: Keep diagnostic components organized and maintainable.
5. Readability: Present system information in a clear interface.
6. Accuracy: Do not report unavailable or unverified information as confirmed data.
7. Open development: Make project documentation and development progress publicly accessible.

Requirements

The intended environment includes:

- Xiaomi Redmi Note 8 Pro ("begonia")
- Android-based operating system
- KernelSU environment
- KernelSU WebUI support
- Required permissions for individual diagnostic interfaces

Some information may require root privileges.

Project Structure

The repository is intended to contain:

BHIE/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── ROADMAP.md
├── docs/
├── screenshots/
├── config/
└── .github/
    ├── ISSUE_TEMPLATE/
    └── PULL_REQUEST_TEMPLATE.md

The actual implementation and release structure may evolve during development.

Development Status

BHIE is currently under development.

Documentation, architecture, diagnostic components, interface improvements, and testing procedures are being developed progressively.

Features should be considered available only when they are present in a published release and documented accordingly.

Roadmap

Core Project

- [x] Establish the public GitHub repository
- [ ] Define the project architecture
- [ ] Complete project documentation
- [ ] Establish the device identification system

Interface

- [ ] Improve the WebUI layout
- [ ] Refine light and dark themes
- [ ] Improve Persian and English localization
- [ ] Improve diagnostic data presentation

Diagnostics

- [ ] CPU monitoring
- [ ] GPU information collection
- [ ] RAM and swap analysis
- [ ] Thermal information collection
- [ ] Battery diagnostics
- [ ] Storage analysis
- [ ] Diagnostic logging
- [ ] Report export

Quality

- [ ] Add structured testing procedures
- [ ] Improve error handling
- [ ] Improve compatibility detection
- [ ] Publish documented releases

Contributing

Contributions, suggestions, bug reports, and improvements are welcome.

Before submitting a contribution:

1. Check existing issues.
2. Describe the proposed change clearly.
3. Include relevant diagnostic information when reporting a bug.
4. Avoid submitting unverified device compatibility claims.
5. Keep changes focused and documented.

See "CONTRIBUTING.md" (CONTRIBUTING.md) for additional information.

Bug Reports

If you encounter an issue, please provide:

- Device model and codename
- Android version
- ROM name and build
- Kernel version
- BHIE version
- Relevant diagnostic logs
- Steps to reproduce the issue

Remove personal information from logs before sharing them publicly.

License

The project's license is defined in the repository's "LICENSE" file.

See that file for the applicable terms of use, modification, and redistribution.

Repository

GitHub: https://github.com/arash25363/BHIE

---

<p align="center">
  <b>BHIE</b><br>
  Built for begonia. Designed for diagnostics.
</p>
