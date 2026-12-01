BHIE

Begonia Hardware & Information Explorer

A device-focused Android system diagnostics and hardware information toolkit for the Xiaomi Redmi Note 8 Pro.

<p align="center">
  <strong>Built for begonia · Designed for diagnostics</strong>
</p><p align="center">
  <a href="https://github.com/arash25363/BHIE">
    <img src="https://img.shields.io/badge/Device-begonia-blue?style=flat-square" alt="Target device">
  </a>
  <a href="https://www.android.com/">
    <img src="https://img.shields.io/badge/Platform-Android-green?style=flat-square" alt="Android">
  </a>
  <a href="https://kernelsu.org/">
    <img src="https://img.shields.io/badge/Root%20Environment-KernelSU-purple?style=flat-square" alt="KernelSU">
  </a>
  <img src="https://img.shields.io/badge/Interface-WebUI-orange?style=flat-square" alt="WebUI">
  <img src="https://img.shields.io/badge/Development-Active-yellow?style=flat-square" alt="Development status">
</p>---

Table of Contents

- "Overview" (#overview)
- "Project Objectives" (#project-objectives)
- "Target Device" (#target-device)
- "Technical Overview" (#technical-overview)
- "Interface" (#interface)
- "Diagnostic Domains" (#diagnostic-domains)
- "Logging and Diagnostic Tools" (#logging-and-diagnostic-tools)
- "Recovery Image Recognition" (#recovery-image-recognition)
- "Data Collection and Privacy" (#data-collection-and-privacy)
- "Requirements" (#requirements)
- "Installation" (#installation)
- "Project Structure" (#project-structure)
- "Development Status" (#development-status)
- "Testing" (#testing)
- "Known Limitations" (#known-limitations)
- "Roadmap" (#roadmap)
- "Bug Reports" (#bug-reports)
- "Contributing" (#contributing)
- "Security" (#security)
- "License" (#license)
- "Contact and Repository" (#contact-and-repository)

---

Overview

BHIE (Begonia Hardware & Information Explorer) is an Android system diagnostics and hardware information project developed specifically for the Xiaomi Redmi Note 8 Pro, internally identified as "begonia".

The project aims to collect, organize, analyze, and present low-level Android system information through a lightweight and accessible WebUI.

Instead of requiring users to manually inspect multiple kernel interfaces, system files, and command-line outputs, BHIE provides an organized interface for viewing device information and diagnostic data.

The project focuses on:

- Hardware information.
- CPU and GPU monitoring.
- RAM and swap statistics.
- Thermal information.
- Battery information.
- Storage and filesystem statistics.
- System diagnostics.
- Diagnostic logging.
- Structured report generation.
- Exportable diagnostic information.

BHIE is designed as a device-specific project. Its primary development and validation target is the Redmi Note 8 Pro rather than generic compatibility with all Android devices.

Project Objectives

The main objectives of BHIE are:

1. Hardware visibility: Present useful information about the device's hardware and system configuration.
2. System monitoring: Collect available resource and performance metrics.
3. Diagnostic analysis: Help identify unusual or unavailable system information.
4. Structured reporting: Organize diagnostic results into readable reports.
5. Device-specific accuracy: Prioritize the actual hardware and software environment of begonia.
6. Lightweight operation: Avoid unnecessary background processes and persistent services.
7. Transparency: Distinguish directly collected values from calculated, estimated, or unavailable values.
8. Maintainability: Keep the project modular, documented, and open to contributions.

---

Target Device

BHIE is primarily developed for the following device:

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

The device codename is the primary identity check.

The MT6785 platform identifier may be used as an additional verification signal, but it is not sufficient by itself to establish device compatibility.

A different device using the same SoC must not automatically be considered compatible with BHIE.

---

Technical Overview

Platform

BHIE is designed around an Android environment with KernelSU integration.

Component| Description
Operating System| Android
Root Environment| KernelSU
User Interface| KernelSU WebUI
Target Architecture| ARM64
Target Device| Xiaomi Redmi Note 8 Pro
Primary Interface| Web-based local interface

BHIE is intended to operate through a WebUI rather than a standalone Android APK.

System Information Sources

Depending on kernel and ROM availability, diagnostic components may obtain information from interfaces such as:

- "/proc"
- "/sys"
- "/sys/class"
- "/sys/devices"

Examples of relevant interfaces include:

- "/proc/stat"
- "/proc/meminfo"
- "/proc/diskstats"
- CPU frequency and policy interfaces.
- Thermal sensor interfaces.
- Battery sysfs interfaces.
- GPU-related sysfs interfaces.
- Memory and zRAM interfaces.

The availability and meaning of individual values depend on the running kernel, ROM, permissions, and driver implementation.

---

Interface

BHIE uses a modular WebUI organized into separate diagnostic sections.

The interface is designed to make system information easier to navigate and understand.

Main Sections

Section| Description
Overview| General device and system summary
CPU| Processor information and monitoring
GPU| Graphics processor information
RAM| Memory and swap statistics
Temperature| Available thermal sensor readings
Battery| Battery status and available health information
Storage| Storage, filesystem, and I/O information
Analysis| Analysis of collected system information
Diagnostics| Diagnostic tools and reports
Export| Exporting diagnostic information

Interface Features

The project interface includes support for:

- Persian and English localization.
- Light and dark themes.
- Organized diagnostic sections.
- Periodic sampling while the interface is open.
- Diagnostic logs and report previews.

The implementation and availability of individual interface features may differ between releases.

---

Diagnostic Domains

CPU

The CPU diagnostic domain focuses on available processor information, including:

- CPU topology.
- Online CPU cores.
- Current frequency.
- Minimum and maximum frequency.
- CPU frequency policies.
- Available governors.
- CPU utilization when sufficient samples are available.

CPU utilization is calculated from changes between multiple samples rather than inferred from a single snapshot.

GPU

The GPU diagnostic domain focuses on available graphics processor information, such as:

- GPU identification.
- Available frequency information.
- GPU utilization when exposed by the driver.
- GPU memory information when available.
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

BHIE should distinguish between:

- Sensor readings.
- Sensor labels.
- Sensor availability.
- Invalid or unavailable values.

A sensor's reported name does not necessarily identify the exact physical component being measured.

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
- Available and used space.
- Mount information.
- Block device information.
- I/O statistics when available.

I/O rates require multiple samples over time.

---

Logging and Diagnostic Tools

BHIE includes diagnostic logging components intended to help investigate system and ROM-related issues.

ROM Problem Logger

Collects selected diagnostic information to help investigate problems associated with the running ROM and system environment.

Path Discovery Logger

Discovers relevant system paths and records information about available diagnostic interfaces.

Its purpose is to help identify where useful information is exposed by the current kernel and ROM.

WebUI Logger

Provides a WebUI-oriented logging interface for viewing and working with diagnostic logs.

Diagnostic Collection

The diagnostic collection system is designed to organize information from different diagnostic components into a structured output.

Diagnostic collection must distinguish between:

- Successfully collected information.
- Missing interfaces.
- Permission errors.
- Unsupported values.
- Collection failures.

A discovered path or writable metadata flag must not be interpreted as proof that an operation was successfully performed.

---

Recovery Image Recognition

BHIE includes a narrowly scoped Recovery Image identification feature.

Its purpose is to determine whether a selected file appears to be an Android boot-format recovery image based on basic file-format recognition.

This feature is limited to format identification.

It does not:

- Verify compatibility with begonia.
- Verify compatibility with a particular ROM or kernel.
- Validate partition layout.
- Verify whether an image can be booted.
- Flash or install an image.
- Restore a recovery partition.
- Perform recovery operations.

Recognition of an image format must not be presented as proof of device compatibility or successful bootability.

---

Data Collection and Privacy

BHIE is designed to collect system information for local diagnostics.

Diagnostic reports may contain device and software information, including:

- Device identifiers and properties.
- Android and ROM build information.
- Kernel information.
- Hardware statistics.
- System paths.
- Diagnostic messages.

Privacy Principles

- Collect only information relevant to the diagnostic task.
- Avoid unnecessary collection of personal information.
- Make diagnostic output understandable.
- Avoid presenting redaction as a guarantee of complete anonymization.
- Review exported logs before publishing or sharing them.

Users should inspect diagnostic reports for personal information before uploading them to public issue trackers.

---

Requirements

The intended environment includes:

- Xiaomi Redmi Note 8 Pro ("begonia").
- An Android-based operating system.
- KernelSU.
- KernelSU WebUI support.
- Required permissions for the diagnostic interfaces being accessed.

Some diagnostic information may require root privileges.

The availability of individual metrics depends on the installed ROM and kernel.

---

Installation

Installation instructions must correspond to an actual published release.

Before installing, verify:

1. The release version.
2. The target device.
3. The required root environment.
4. The installation instructions included with that release.

Release packages and installation instructions should be published in the repository's Releases section when ready.

"View BHIE Releases" (https://github.com/arash25363/BHIE/releases)

---

Project Structure

The repository is organized to separate implementation, documentation, configuration, and project management files.

The planned structure is:

BHIE/
├── README.md
├── CHANGELOG.md
├── ROADMAP.md
├── CONTRIBUTING.md
├── SECURITY.md
├── SUPPORT.md
├── LICENSE
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── DEVICE_COMPATIBILITY.md
│   ├── DIAGNOSTICS.md
│   ├── DATA_SOURCES.md
│   ├── METRICS.md
│   ├── PERMISSIONS.md
│   ├── LOGGING.md
│   ├── EXPORT_FORMAT.md
│   ├── TESTING.md
│   └── KNOWN_LIMITATIONS.md
│
├── specs/
│   ├── CPU.md
│   ├── GPU.md
│   ├── RAM.md
│   ├── BATTERY.md
│   ├── STORAGE.md
│   └── THERMAL.md
│
├── config/
├── screenshots/
│
└── .github/
    ├── ISSUE_TEMPLATE/
    └── PULL_REQUEST_TEMPLATE.md

This represents the intended documentation and repository organization. Not every listed file or directory is necessarily present in the current repository.

---

Development Status

BHIE is under active development.

Development is organized around incremental releases, diagnostic improvements, interface refinements, and documentation.

Release History

Version| Status| Notes
"0.3.0"| Development release| Initial multi-section diagnostic interface
"0.3.2.1"| Tested by project owner| Expanded diagnostic development
"0.3.2.2"| Tested by project owner| ROM Problem Logger, Path Discovery Logger, WebUI Logger, and diagnostic collection improvements

Testing statements in this table refer to testing performed by the project owner on their device. They do not imply independent testing across every ROM, kernel, or device configuration.

For detailed changes, see "CHANGELOG.md" (CHANGELOG.md).

---

Testing

Testing is an important part of BHIE development.

The project is primarily evaluated on the Xiaomi Redmi Note 8 Pro ("begonia").

Testing may cover:

- Device identification.
- Diagnostic interface availability.
- CPU and GPU information.
- RAM and swap reporting.
- Battery information.
- Thermal readings.
- Storage information.
- Logging behavior.
- WebUI behavior.
- Exported diagnostic reports.

Reporting Test Results

When documenting a test, include:

- BHIE version.
- Device codename.
- Android version.
- ROM and build.
- Kernel version.
- KernelSU version.
- Test result.
- Relevant logs or screenshots.

A successful test on one software configuration does not automatically establish compatibility with every other configuration.

---

Known Limitations

BHIE operates within the information exposed by the running Android system.

Important limitations include:

- Some kernels do not expose all hardware metrics.
- Sensor labels may not identify physical components precisely.
- Current and average battery readings may use driver-specific conventions.
- CPU utilization requires multiple samples.
- I/O rates require measurements over time.
- GPU information depends on driver interfaces.
- zRAM statistics may differ between kernel implementations.
- Some diagnostic paths may be inaccessible.
- Permission metadata does not prove that a write operation will succeed.
- Log redaction may not identify every personal or sensitive value.

Unavailable information should be reported as unavailable rather than replaced with invented values.

---

Roadmap

The roadmap describes planned development. Items are not considered implemented until they are included in a release.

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
- [ ] Add more diagnostic examples.
- [ ] Improve contribution guidelines.

---

Bug Reports

Bug reports and technical feedback are welcome.

Before opening an issue, provide as much relevant information as possible.

Recommended information:

Field| Example
BHIE Version| "0.3.2.2"
Device| "begonia"
Android Version| Android 16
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

Contributions may include:

- Bug fixes.
- Diagnostic improvements.
- Documentation.
- Interface improvements.
- Testing and validation.
- Technical analysis.
- Feature proposals.

Before submitting changes, review the contribution guidelines.

"Read CONTRIBUTING.md" (CONTRIBUTING.md)

---

Security

Security-related problems should be reported responsibly.

Do not publish sensitive security details or private diagnostic information in public issues.

See "SECURITY.md" (SECURITY.md) for the project's security reporting policy.

---

License

The applicable license and redistribution terms are defined in the repository's "LICENSE" file.

If no license file is present, the project's reuse and redistribution permissions should not be assumed.

---

Contact and Repository

Project: BHIE
Repository: "github.com/arash25363/BHIE" (https://github.com/arash25363/BHIE)
Primary Device: Xiaomi Redmi Note 8 Pro ("begonia")

For questions, bug reports, and development discussions, use the repository's GitHub Issues and Discussions when available.

---

<p align="center">
  <strong>BHIE</strong><br>
  Begonia Hardware & Information Explorer<br><br>
  <em>Built for begonia. Designed for diagnostics.</em>
</p>
