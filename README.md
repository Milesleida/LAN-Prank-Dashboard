# LAN Prank Dashboard

A temporary, password-protected local-network dashboard for running a small set of consent-based pranks on a Windows 11 host.

The project is designed around a **Hak5 USB Rubber Ducky (2022 model)** as an optional launcher. The Ducky can start a bootstrap script that downloads a published application release from GitHub and launches it on the host. Other devices on the same local network can then connect to the dashboard using the host computer's LAN IP address.

> **Project status:** This README describes the intended design. It does not mean every feature is already implemented or tested.

## How it is intended to work

1. The Rubber Ducky is connected to the Windows 11 host.
2. Its launcher starts a visible bootstrap process.
3. The bootstrap downloads a versioned release from this GitHub repository over HTTPS.
4. The release is verified before it is run, then extracted to a temporary session directory.
5. The host application asks the person at the host computer to approve starting the session.
6. Once approved, the application starts the local web server and displays the dashboard address and session status.
7. An authorized visitor opens that address from another device on the same network and signs in with the session password.
8. Dashboard actions are sent to the host application. The **host computer**, not the visitor's device, is the computer on which the agreed effects run.
9. The session can be stopped from the host at any time. The application also attempts to stop the session when the specific Ducky device is disconnected.

## Planned dashboard actions

- **Rickroll:** Open a configured Rick Astley video on the host, subject to the host session's approval and normal browser behavior.
- **Mouse prank:** Run a brief, bounded mouse-movement effect on the host. The host user must be able to stop it immediately.
- **Among Us sound:** Play a randomly selected, locally stored Among Us sound effect on the host. The host user controls the volume; the application must not force maximum volume.

Sound files are not included unless their use and redistribution are permitted. Add only audio files you have the right to use.

## Safety and consent

This project is intended for a computer whose user has agreed to participate. It must not be used as a covert remote-access tool.

The implementation should follow these rules:

- Show a clear local confirmation before starting a prank session.
- Keep a visible status indicator and an obvious **Stop session** control on the host.
- Require a password for dashboard access; do not use a hard-coded shared password.
- Keep controls limited to the three documented prank actions.
- Do not provide arbitrary command execution, file browsing, shell access, or general remote-control functionality.
- Do not hide the application, disguise its process, or install persistence.
- Do not request administrator privileges unless a separately documented feature truly requires them.
- Do not change Windows startup settings, scheduled tasks, services, or registry run keys.
- Do not change system volume without the host user's explicit approval. Never force volume to maximum.
- Stop active effects when the session ends and restore any temporary state the application changed.
- Bind the web server only to the local network interfaces needed for the session. Do not expose it to the public internet or configure router port forwarding.
- Use authenticated requests and protect the session against cross-site request forgery and unauthorized repeated actions.
- Treat USB-removal detection as a convenience, not the only way to stop the session. Always provide a local stop control.

## Temporary session and cleanup

The intended design avoids a permanent installation:

- Downloaded application files are placed in a dedicated temporary session directory.
- No background startup entry, Windows service, scheduled task, or persistence mechanism is created.
- Stopping the session shuts down the web server and host-side action handler.
- The application stops any sound playback and mouse effect it started.
- Temporary files are removed after the application exits, where possible.

Closing a browser tab on a remote device does **not** necessarily mean the whole server should stop: other authorized visitors may still be connected. The host's Stop session control, application exit, or confirmed removal of the specific Rubber Ducky should end the session.

USB device identification must be tested on the target Windows system. A Rubber Ducky presents itself as a USB HID device, and Windows may not expose a stable unique identity in every configuration. The application must not treat the removal of any arbitrary keyboard as proof that the Ducky was unplugged.

## Repository layout

The planned repository layout is:

```text
LAN-Prank-Dashboard/
├── launcher/
│   └── ducky.txt
├── application/
│   ├── Server.ps1
│   ├── Dashboard.html
│   ├── Pranks.ps1
│   ├── USBMonitor.ps1
│   └── Cleanup.ps1
├── sounds/
│   └── among-us/
├── config/
│   └── settings.json
└── README.md
```

Files and folders may change as development progresses. Do not assume a component exists until it has been committed to the repository.

## Requirements

### Host computer

- Windows 11
- Windows PowerShell 5.1 or a supported PowerShell 7 release, depending on the implementation
- A network connection shared with the device opening the dashboard
- Permission to run the downloaded scripts under the host's normal user account

### Controller device

- A modern web browser
- Connection to the same trusted local network as the host
- The session password

### Rubber Ducky

- Hak5 USB Rubber Ducky (2022 model)
- A compatible DuckyScript launcher

## Network and security notes

The dashboard is intended for a trusted private LAN only. The host firewall may ask whether to allow the application to accept local network connections; allow access only on a trusted **Private** network if you choose to proceed.

The application should use a randomly generated session password and a secure password-verification approach. Do not commit passwords, password hashes intended for reuse, API tokens, private signing keys, or other secrets to GitHub.

A public GitHub repository is suitable for distributing the application, but releases should be versioned and their integrity checked. A checksum downloaded from the same compromised source does not independently prove authenticity; stronger release-signing verification is preferable.

Do not use this project on public Wi-Fi, an untrusted network, or a computer whose user has not agreed to the session.

## Development and release workflow

1. Implement and test the host application independently of the Rubber Ducky.
2. Confirm that login, action authorization, host-side effects, and the Stop session control work correctly.
3. Test cleanup after normal shutdown, browser disconnection, application crash, and network interruption.
4. Test Ducky detection using the exact Ducky hardware and Windows version. Retain a manual stop path if detection fails.
5. Publish a versioned GitHub Release with the application files and integrity information.
6. Update the launcher to retrieve only the intended release asset and verify it before execution.
7. Test the complete workflow on a machine where the host user is present and has explicitly approved the session.

## Disclaimer

This is an experimental local-network prank project, not a security product or remote administration tool. The operator is responsible for obtaining consent, respecting local laws and network policies, and testing the software safely. The project should remain transparent, temporary, authenticated, and easy to stop.
