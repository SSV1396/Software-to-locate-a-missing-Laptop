# Secure Device Recovery and Mobile Security Lab

This repository documents endpoint and mobile security labs focused on locating missing devices, testing mobile security tools, and reviewing IoT security concepts. The project emphasizes defensive recovery planning and safe testing environments.

## Project Scope

| Area | Focus |
| --- | --- |
| Lost device response | Device tracking, recovery workflow, and risk reduction |
| Mobile security | Android emulator setup and mobile security app review |
| Endpoint protection | Testing tools in a controlled lab environment |
| IoT security | Raspberry Pi, Arduino, and connected-device risk concepts |
| Security operations | Documentation of controls, evidence, and lessons learned |

## Lost or Stolen Device Recovery

The first part of the lab reviewed device recovery software and the security value of location tracking, remote status reporting, and recovery workflow planning.

Defensive considerations:

- Enable device tracking before loss occurs.
- Protect accounts with strong authentication.
- Avoid storing sensitive files without encryption.
- Use remote lock or wipe capabilities when available.
- Report stolen devices through approved organizational procedures.
- Preserve evidence without attempting unsafe recovery actions.

Evidence:

<img width="414" height="176" alt="Device recovery software review" src="https://github.com/user-attachments/assets/adf74b97-3783-418a-9799-10f09672db38" />

<img width="414" height="179" alt="Tracking and location feature review" src="https://github.com/user-attachments/assets/4588e6ae-3a68-4100-bfc2-007dfe35992b" />

<img width="411" height="106" alt="Recovery software download page" src="https://github.com/user-attachments/assets/9498afab-f8e6-4c3b-83fa-112ce5cfe05c" />

## Android Emulator and Security App Testing

The lab also used an Android emulator to create a controlled environment for testing mobile security tools. This approach allows app review and security experimentation without risking a primary mobile device.

Activities included:

- Installing an Android emulator.
- Launching an Android test environment.
- Accessing the app marketplace.
- Installing mobile security tools.
- Reviewing app behavior and security capabilities.

Evidence:

<img width="468" height="236" alt="Android emulator setup" src="https://github.com/user-attachments/assets/fa470cc3-ebd8-428a-8507-a6f3d0b81ee3" />

<img width="468" height="264" alt="Android emulator running" src="https://github.com/user-attachments/assets/dd724ef6-5fd1-4f2f-bf59-0cd146b6731f" />

<img width="468" height="264" alt="Mobile security app testing" src="https://github.com/user-attachments/assets/515443ea-a0e7-4be1-ad4f-3e5a228003f0" />

## IoT Security Review

The final section reviewed Internet of Things security concepts using common maker platforms such as Raspberry Pi and Arduino as examples. The focus was on understanding how connected devices introduce risk when they are deployed without secure configuration and monitoring.

Security topics:

- Default credentials and weak authentication
- Insecure network exposure
- Firmware and patch management
- Device inventory and ownership
- Network segmentation for IoT devices
- Logging and monitoring limitations

## Recommended Controls

- Use device encryption and screen lock controls.
- Enable remote locate, lock, and wipe where supported.
- Keep mobile operating systems and apps updated.
- Use MFA for recovery and management accounts.
- Separate IoT devices from trusted workstation networks.
- Maintain an inventory of mobile and IoT assets.
- Test tools in emulators or lab devices before production use.

## Skills Demonstrated

- Device recovery planning
- Mobile security testing
- Android emulator setup
- Endpoint protection review
- IoT security risk analysis
- Defensive documentation
- Security control recommendations

## Portfolio Summary

This project demonstrates practical knowledge of mobile and endpoint security from a defensive operations perspective: prepare devices before loss, test safely in isolated environments, and reduce risk through authentication, encryption, segmentation, and documented recovery procedures.
