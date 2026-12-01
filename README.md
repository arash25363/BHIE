BHIE — Begonia Hardware & Information Explorer

<p align="center">
  <img src="https://img.shields.io/badge/Project-BHIE-blue?style=for-the-badge" alt="BHIE">
  <img src="https://img.shields.io/badge/Device-Redmi%20Note%208%20Pro-orange?style=for-the-badge" alt="Redmi Note 8 Pro">
  <img src="https://img.shields.io/badge/Codename-begonia-green?style=for-the-badge" alt="begonia">
</p><p align="center">
  <img src="https://img.shields.io/badge/Android-11%2B-brightgreen?style=flat-square" alt="Android 11+">
  <img src="https://img.shields.io/badge/Architecture-ARM64-blue?style=flat-square" alt="ARM64">
  <img src="https://img.shields.io/badge/Interface-KernelSU%20WebUI-purple?style=flat-square" alt="KernelSU WebUI">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square" alt="MIT License">
  <img src="https://img.shields.io/badge/Release-v0.3.2.2-orange?style=flat-square" alt="Version 0.3.2.2">
  <img src="https://img.shields.io/badge/Status-Development-red?style=flat-square" alt="Development">
</p>BHIE (Begonia Hardware & Information Explorer) is an Android diagnostic and system-information project designed primarily for the Xiaomi Redmi Note 8 Pro ("begonia").

The project aims to collect, inspect, and present hardware and software information through a KernelSU WebUI interface, with diagnostic logging tools to help investigate device-specific issues.

---

Navigation

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#target-device">Device</a> ·
  <a href="#technical-overview">Technical</a> ·
  <a href="#diagnostic-domains">Diagnostics</a> ·
  <a href="#logging-tools">Logging</a>
</p>
<p align="center">
  <a href="#recovery-image-recognition">Image Recognition</a> ·
  <a href="#release-information">Release</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#installation">Installation</a>
</p>
<p align="center">
  <a href="#data-collection-and-privacy">Privacy</a> ·
  <a href="#known-limitations">Limitations</a> ·
  <a href="#development-roadmap">Roadmap</a> ·
  <a href="#bug-reports">Bug Reports</a> ·
  <a href="#contributing">Contributing</a> ·
  <a href="#license">License</a>
</p>---

Overview

BHIE is being developed to provide a practical diagnostic environment for examining Android device information.

Main objectives

- Collect useful hardware and software information.
- Inspect available system interfaces and diagnostic paths.
- Help investigate ROM-specific and device-specific problems.
- Provide diagnostic logs for troubleshooting.
- Keep the project focused on the Redmi Note 8 Pro.
- Present collected information through a KernelSU WebUI.

BHIE is a development project. Its features and internal implementation may change between releases.

Target Device

Property| Target
Device| Xiaomi Redmi Note 8 Pro
Codename| "begonia"
SoC| MediaTek Helio G90T
Platform| MT6785
Architecture| ARM64
Android support target| Android 11 and newer
Interface| KernelSU WebUI

Device identification: The "begonia" device identity is the primary target check. The MT6785 platform identifier is supplementary information and must not be treated as sufficient proof that another device is supported.

BHIE is not intended to be a universal diagnostic tool for every MediaTek device.

Technical Overview

BHIE uses Android system interfaces to retrieve available information.

Depending on the device, kernel, ROM, permissions, and available system interfaces, information may be obtained from sources such as:

- "/proc"
- "/sys"
- Android system properties
- Kernel-exposed hardware interfaces
- Battery and power-supply interfaces
- Memory and storage statistics
- KernelSU-provided execution environment

Not every interface exists on every Android build. Missing or inaccessible values should be treated as unavailable rather than automatically interpreted as hardware failures.

Diagnostic Domains

BHIE is intended to organize system information into several diagnostic areas.

Domain| Purpose
CPU| Processor information and available frequency data
GPU| Graphics processor information and available metrics
RAM| Memory usage and related statistics
Temperature| Available thermal sensor readings
Battery| Battery status and available electrical information
Storage| Storage capacity and filesystem information
Analysis| Presentation of collected diagnostic information
Diagnostics| Investigation of available system interfaces

The accuracy and availability of individual metrics depend on the underlying kernel and ROM implementation.

Logging Tools

BHIE v0.3.2.2 includes diagnostic logging components intended to help investigate device-specific issues.

Included tools

Component| Purpose
"bhie-collect.sh"| Collection dispatcher
ROM Problem Logger| Collects information related to ROM problems
Path Discovery Logger| Discovers and records available system paths
WebUI Logger| Records relevant WebUI diagnostic information

Path Discovery

The Path Discovery Logger is intended to identify relevant system paths and record information about their availability and metadata.

A discovered path does not necessarily mean that the corresponding interface is fully functional or that its values are accurate.

Diagnostic Collection

The collection dispatcher coordinates the available diagnostic collection components.

Collected logs should be reviewed before being shared publicly because they may contain device-specific information.

Recovery Image Recognition

BHIE's Recovery Image Recognition feature has a deliberately limited scope.

Its purpose is to inspect a selected file and determine whether its structure appears to match an Android boot-image format.

Scope

- Inspect the selected image file.
- Examine recognizable Android boot-image structure.
- Report whether the file appears to be an Android boot image.

Explicit limitations

This feature does not:

- Verify compatibility with "begonia".
- Validate ROM or kernel compatibility.
- Verify partition layout.
- Flash or install an image.
- Restore or modify recovery partitions.
- Guarantee that a recognized image is bootable.

Recognizing an image format is not the same as validating its compatibility or safety.

Release Information

<badge color="warning">Development Release</badge>

Current documented release: v0.3.2.2

- Release type: Development
- Android target: 11+
- Architecture: ARM64
- Interface: KernelSU WebUI

Downloads

- "Download BHIE v0.3.2.2" (https://github.com/arash25363/BHIE/releases/download/v0.3.2.2/BHIE-v0.3.2.2.zip)
- "View release notes" (https://github.com/arash25363/BHIE/releases/tag/v0.3.2.2)
- "All releases" (https://github.com/arash25363/BHIE/releases)

Versions "0.3.2.1" and "0.3.2.2" have been tested by the project owner on their device. This does not represent independent testing across all ROMs, kernels, or device configurations.

This release is a development build, not a Beta or Stable release.

Requirements

- Xiaomi Redmi Note 8 Pro ("begonia").
- ARM64 Android environment.
- Android 11 or newer.
- KernelSU with WebUI support.
- Required permissions for the diagnostic operations being used.

Some information may remain unavailable if the installed kernel or ROM does not expose the required interfaces.

Installation

1. Download the ZIP package from the "Releases page" (https://github.com/arash25363/BHIE/releases).
2. Open the KernelSU application.
3. Navigate to the module installation section.
4. Select the downloaded BHIE ZIP package.
5. Complete the installation process.
6. Reboot if required by the installation process.
7. Open the module's WebUI from KernelSU.

Installation behavior may vary depending on the installed KernelSU version and device environment.

Data Collection and Privacy

BHIE is designed for local device diagnostics.

Before sharing diagnostic logs:

- Review the contents of the generated files.
- Remove personal or sensitive information when necessary.
- Avoid publishing identifiers or private device details.
- Remember that automated redaction cannot guarantee removal of every sensitive value.

Path discovery records information about discovered interfaces. A path's presence or writable metadata should not be interpreted as proof that modifying it is safe or supported.

Known Limitations

- BHIE is primarily designed for "begonia".
- Available metrics depend on the kernel and ROM.
- Some system paths may be missing, restricted, or behave differently across builds.
- Sensor readings may differ from actual hardware conditions.
- Diagnostic output may contain unavailable or incomplete values.
- Path discovery does not guarantee that a discovered interface is usable.
- Recovery Image Recognition does not perform compatibility validation.
- Development releases may contain incomplete or changing features.

Development Roadmap

Planned development areas include:

- Improving diagnostic accuracy.
- Expanding hardware information collection.
- Improving ROM problem investigation.
- Improving path discovery and reporting.
- Refining WebUI presentation.
- Improving diagnostic log organization.
- Expanding documentation.
- Testing across additional "begonia" ROM and kernel configurations.

Roadmap items are development goals and are not guarantees of inclusion in a particular release.

Bug Reports

If you encounter a problem, open an issue in the repository:

"Report a bug" (https://github.com/arash25363/BHIE/issues)

When reporting an issue, include:

- BHIE version.
- Android version.
- ROM name and build.
- Kernel version.
- KernelSU version.
- Relevant diagnostic logs.
- Steps required to reproduce the problem.

Review logs and remove private information before uploading them.

Contributing

Contributions, suggestions, and bug reports are welcome.

You can contribute by:

- Reporting reproducible bugs.
- Suggesting diagnostic improvements.
- Improving documentation.
- Reviewing source code.
- Testing supported configurations.
- Submitting pull requests.

Please keep changes relevant to the project's primary target and document any device-specific assumptions.

License

BHIE is distributed under the MIT License.

See the "LICENSE" (LICENSE) file for the full license text.

---

<p align="center">
  <b>BHIE — Begonia Hardware & Information Explorer</b>
  <br>
  Developed for Redmi Note 8 Pro (begonia)
  <br>
  <a href="https://github.com/arash25363/BHIE">GitHub Repository</a>
</p>
