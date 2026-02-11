## Overview

This page provides an overview of Hasan Edrees's contribution to the AESD Final Project: Lightweight Industrial SCADA System Using Buildroot on Raspberry Pi CM5 and PLC.

## Video Outline

The video demonstrates the functionality of the industrial control system:

    1. Raspberry Pi CM5 Setup: Booting the custom lightweight Linux image generated via Buildroot.

    2. MQTT Communication Flow: A demonstration of the bridge between the local Mosquitto broker on the CM5 and the HiveMQ Cloud broker.

    3. Hardware Interaction: * Real-time monitoring of Siemens LOGO! PLC input states.

        Controlling PLC outputs directly from the web interface.

    4. Web Interface: Live state updates via WebSockets on the frontend.

## Challenges

The most significant challenges during the implementation of this project were:

    1. Buildroot Configuration for CM5: As the Compute Module 5 is a relatively new platform, integrating the correct Wi-Fi drivers and binary firmware into the Buildroot image was a complex task.

    2. Dual-MQTT Architecture: Synchronizing the local broker (for real-time PLC data) with the cloud broker (HiveMQ for remote web access) required precise Python backend management to minimize latency and ensure data consistency.

    3. PLC Integration: Ensuring reliable Ethernet communication between the CM5 and the Siemens LOGO! PLC while simultaneously maintaining a stable Wi-Fi uplink to the cloud.

## Lessons Learned

The core competencies gained from this project include:

    1. Advanced Buildroot Customization: Creating a minimal, industrial-grade Linux system containing specific Python dependencies and networking utilities.

    2. Industrial IoT Protocols: Gaining a deep understanding of MQTT as a bridge technology between local field-level hardware (PLC) and cloud-based applications.

    3. Cross-Platform Integration: Successfully linking low-level embedded Linux infrastructure with high-level Python backends and modern web technologies (JavaScript/WebSockets).



https://github.com/user-attachments/assets/4e7f6fc7-127f-4dd0-8ae0-bdaf2ff095d1

