<p align="center">
  <img src="https://img.shields.io/badge/BHIE-Begonia%20Hardware%20%26%20Information%20Explorer-2563EB?style=for-the-badge&logo=android&logoColor=white" alt="BHIE">
</p><h1 align="center">BHIE</h1><p align="center">
  <strong>Begonia Hardware & Information Explorer</strong>
</p><p align="center">
  A device-focused Android diagnostics and hardware information project for the Xiaomi Redmi Note 8 Pro.
</p><p align="center">
  <a href="https://github.com/arash25363/BHIE/releases">
    <img src="https://img.shields.io/badge/Release-v0.3.2.2-orange?style=flat-square&logo=github" alt="Latest published development release">
  </a>
  <img src="https://img.shields.io/badge/Release%20Type-Development-yellow?style=flat-square" alt="Development release">
  <img src="https://img.shields.io/badge/Device-begonia-blue?style=flat-square" alt="Target device">
  <img src="https://img.shields.io/badge/Platform-Android-green?style=flat-square&logo=android" alt="Android">
  <img src="https://img.shields.io/badge/Architecture-ARM64-blueviolet?style=flat-square" alt="ARM64">
  <img src="https://img.shields.io/badge/Interface-KernelSU%20WebUI-purple?style=flat-square" alt="KernelSU WebUI">
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square" alt="MIT License">
  </a>
</p><p align="center">
  <a href="https://github.com/arash25363/BHIE/releases">Releases</a> ·
  <a href="https://github.com/arash25363/BHIE/issues">Issues</a> ·
  <a href="https://github.com/arash25363/BHIE">Repository</a>
</p>---

Overview

BHIE (Begonia Hardware & Information Explorer) is an Android system diagnostics and hardware information project developed primarily for the Xiaomi Redmi Note 8 Pro, internally identified as "begonia".

The project aims to make low-level system information easier to collect, inspect, analyze, and report through an organized KernelSU WebUI.

BHIE focuses on device-specific diagnostics rather than claiming universal compatibility with every Android device.

Project goals

- Collect useful hardware and system information.
- Inspect available CPU and GPU information.
- Report RAM, swap, and zRAM statistics.
- Read available thermal and battery information.
- Inspect storage and filesystem information.
- Discover relevant system interfaces and paths.
- Collect diagnostic logs.
- Organize diagnostic information into readable reports.
- Distinguish unavailable data from actual zero values.
- Keep diagnostic operations transparent and maintainable.

Table of Contents

- "Target Device" (#target-device)
- "Technical Overview" (#technical-overview)
- "Diagnostic Domains" (#diagnostic-domains)
- "Logging Tools" (#logging-tools)
- "Recovery Image Recognition" (#recovery-image-recognition)
- "Release Information" (#release-information)
- "Requirements" (#requirements)
- "Installation" (#installation)
- "Data Collection and Privacy" (#data-collection-and-privacy)
- "Known Limitations" (#known-limitations)
- "Development Roadmap" (#development-roadmap)
- "Bug Reports" (#bug-reports)
- "License" (#license)

---

Target Device

BHIE is primarily designed for the following device:

Property| Specification
Manufacturer| Xiaomi
Device| Redmi Note 8 Pro
Codename| "begonia"
SoC| MediaTek Helio G90T
Platform| MediaTek MT6785
CPU Architecture| ARM64
GPU| Mali-G76 MC4
Display Resolution| 1080 × 2340
Primary Target| "begonia"

Device Identification

The device codename "begonia" is the primary device identity check.

The MT6785 platform identifier can be used as an additional verification signal, but it is not sufficient by itself to establish compatibility.

A different device using the same SoC must not automatically be considered compatible with BHIE.

---

Technical Overview

Platform

Component| Description
Operating System| Android
Root Environment| KernelSU
Interface| KernelSU WebUI
Target Architecture| ARM64
Primary Device| Redmi Note 8 Pro
Project Type| Android system diagnostics

BHIE is intended to operate through a local WebUI rather than as a standalone Android APK.

System Information Sources

Depending on the running ROM, kernel, driver, and permissions, diagnostic components may inspect interfaces such as:

- "/proc"
- "/sys"
- "/sys/class"
- "/sys/devices"

Examples of relevant system interfaces:

Interface| Diagnostic Purpose
"/proc/stat"| CPU time statistics
"/proc/meminfo"| Memory information
"/proc/diskstats"| Block device I/O statistics
CPU frequency interfaces| Frequency and policy information
Thermal interfaces| Available temperature readings
Battery interfaces| Battery status and measurements
GPU interfaces| Driver-exposed graphics information
zRAM interfaces| Compressed-memory statistics

The availability and interpretation of these values depend on the running system.

---

Diagnostic Domains

BHIE's diagnostic scope is organized into several hardware and system categories.

CPU

Available CPU information may include:

- CPU topology.
- Online processor cores.
- Current frequency.
- Minimum and maximum frequency.
- Frequency policies.
- Available governors.
- CPU utilization when sufficient samples are available.

CPU utilization must be calculated from changes between multiple samples, not inferred from a single snapshot.

GPU

Depending on the graphics driver, available information may include:

- GPU identification.
- Frequency information.
- Utilization.
- GPU memory information.
- Available operating performance points.

Not every kernel exposes all GPU metrics.

RAM and Swap

Memory diagnostics may include:

- Total RAM.
- Available memory.
- Free memory.
- Cached memory.
- Swap usage.
- zRAM information.
- Memory pressure information when available.

Temperature

Thermal diagnostics collect available temperature readings from exposed system interfaces.

BHIE should distinguish between sensor readings, sensor labels, unavailable values, and invalid readings.

A sensor label does not necessarily identify the exact physical component being measured.

Battery

Battery diagnostics may include:

- Battery percentage.
- Voltage.
- Temperature.
- Charging status.
- Current readings.
- Charge capacity information.
- Cycle count when exposed by the device.

Battery values depend on the charging driver and kernel implementation.

Storage

Storage diagnostics focus on:

- Filesystem information.
- Used and available space.
- Mount information.
- Block device information.
- I/O statistics when available.

I/O rates require multiple samples over time.

---

Logging Tools

BHIE includes diagnostic logging components intended to help investigate system and ROM-related issues.

Component| Purpose
ROM Problem Logger| Collects selected information for investigating ROM and system issues
Path Discovery Logger| Discovers relevant system paths and records available diagnostic interfaces
WebUI Logger| Provides a WebUI-oriented logging interface
"bhie-collect.sh"| Acts as a diagnostic collection dispatcher

Diagnostic Collection

The collection process is intended to organize information from different diagnostic components into a structured output.

Diagnostic results should distinguish between:

- Successfully collected information.
- Missing interfaces.
- Permission errors.
- Unsupported values.
- Collection failures.

A discovered path or writable metadata flag must not be interpreted as proof that an operation was successfully performed.

---

Recovery Image Recognition

BHIE's Recovery Image Recognition feature has a deliberately limited scope.

Its purpose is to identify whether a selected file appears to use an Android boot-image format.

This is format recognition only.

It does not:

- Verify compatibility with "begonia".
- Verify compatibility with a specific ROM or kernel.
- Validate partition layout.
- Guarantee that an image can boot.
- Flash or install an image.
- Restore a recovery partition.
- Perform recovery operations.

Recognizing a file format must never be presented as proof of device compatibility.

---

Release Information

<details open>
<summary><strong>Current published development release — v0.3.2.2</strong></summary>The "v0.3.2.2" release is a development release for the Redmi Note 8 Pro.

Release information

Property| Value
Version| "0.3.2.2"
Release type| Development
Android target| Android 11+
Architecture| ARM64
Interface| KernelSU WebUI
Target device| "begonia"

Included development components

- ROM Problem Logger.
- Path Discovery Logger.
- WebUI Logger.
- "bhie-collect.sh" collection dispatcher.

"View v0.3.2.2 Release" (https://github.com/arash25363/BHIE/releases/tag/v0.3.2.2)

"Download BHIE-v0.3.2.2.zip" (https://github.com/arash25363/BHIE/releases/download/v0.3.2.2/BHIE-v0.3.2.2.zip)

</details>Testing Status

Versions "0.3.2.1" and "0.3.2.2" have been tested by the project owner on their device.

This statement describes owner testing. It does not imply independent validation across every ROM, kernel, or device configuration.

BHIE is under development. Features and implementation may change between releases.

---

Requirements

The intended environment includes:

- Xiaomi Redmi Note 8 Pro ("begonia").
- Android-based operating system.
- KernelSU.
- KernelSU WebUI support.
- Required permissions for the diagnostic interfaces being accessed.

The published release documentation should be checked for version-specific requirements before installation.

---

Installation

1. Open the "BHIE Releases" (https://github.com/arash25363/BHIE/releases) page.
2. Select the release you want to use.
3. Read the release notes.
4. Download the corresponding release package.
5. Follow the installation instructions provided with that release.

Do not assume that installation instructions for one release necessarily apply to another release.

---

Data Collection and Privacy

BHIE is designed to collect system information for local diagnostics.

Diagnostic reports may contain:

- Device properties.
- Android and ROM build information.
- Kernel information.
- Hardware statistics.
- System paths.
- Diagnostic messages.

Privacy Principles

- Collect information relevant to the diagnostic task.
- Avoid unnecessary personal information.
- Make diagnostic output understandable.
- Do not present redaction as a guarantee of complete anonymization.
- Review exported logs before sharing them publicly.

Always inspect diagnostic reports for personal information before uploading them to public issue trackers.

---

Known Limitations

BHIE operates within the information exposed by the running Android system.

Important limitations include:

- Some kernels do not expose all hardware metrics.
- Sensor labels may not identify physical components precisely.
- Battery current readings may use driver-specific conventions.
- CPU utilization requires multiple samples.
- I/O rates require measurements over time.
- GPU information depends on driver interfaces.
- zRAM statistics may differ between kernel implementations.
- Some diagnostic paths may be inaccessible.
- Permission metadata does not prove that a write operation will succeed.
- Log redaction may not identify every personal or sensitive value.

Unavailable information should be reported as unavailable rather than replaced with invented values.

---

Development Roadmap

The following list describes development goals. An item should only be considered implemented when it is actually included in a release.

Core Development

- [ ] Complete repository documentation.
- [ ] Refine device identification.
- [ ] Improve diagnostic architecture.
- [ ] Improve error reporting.
- [ ] Expand automated validation.

Monitoring

- [ ] Improve CPU sampling.
- [ ] Expand GPU information collection.
- [ ] Improve memory and zRAM analysis.
- [ ] Improve thermal reporting.
- [ ] Improve battery diagnostics.
- [ ] Expand storage and I/O analysis.

Diagnostics

- [ ] Improve ROM problem analysis.
- [ ] Expand path discovery.
- [ ] Improve diagnostic report structure.
- [ ] Improve export functionality.
- [ ] Expand logging capabilities.

Interface

- [ ] Improve WebUI usability.
- [ ] Refine responsive layouts.
- [ ] Improve Persian and English localization.
- [ ] Refine light and dark themes.

Quality and Documentation

- [ ] Expand technical specifications.
- [ ] Improve testing documentation.
- [ ] Add diagnostic examples.
- [ ] Improve contribution guidelines.

---

Bug Reports

Bug reports and technical feedback are welcome.

Before opening an issue, include as much relevant information as possible.

Field| Information
BHIE Version| Installed version
Device| Device codename
Android Version| Android version
ROM| ROM name and build
Kernel| Kernel version
KernelSU| Installed version
Issue Type| Bug / Incorrect Data / UI
Reproduction| Steps to reproduce

Include relevant logs or screenshots when possible.

Remove personal information from logs before sharing them publicly.

"Open a Bug Report" (https://github.com/arash25363/BHIE/issues)

---

Contributing

BHIE is an open development project.

Potential contributions include:

- Bug fixes.
- Diagnostic improvements.
- Documentation.
- Interface improvements.
- Testing and validation.
- Technical analysis.
- Feature proposals.

Contributions should be relevant to the project's device-specific goals and should clearly document any changes to diagnostic behavior.

---

License

BHIE is distributed under the MIT License.

See the "LICENSE" (LICENSE) file for the complete license text.

---

Repository

<p align="center">
  <a href="https://github.com/arash25363/BHIE">
    <img src="https://img.shields.io/badge/GitHub-arash25363%2FBHIE-181717?style=for-the-badge&logo=github" alt="GitHub Repository">
  </a>
</p><p align="center">
  <strong>BHIE</strong><br>
  Begonia Hardware & Information Explorer<br><br>
  <em>Built for begonia. Designed for diagnostics.</em>
</p>
