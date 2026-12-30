
# Offline File Transfer

A lightweight Python-based HTTP server designed to improve workplace efficiency by transferring files, software packages, drivers, and configuration files between machines without requiring or dependency on internet connection.

## Use Cases
- Transfer installation packages to newly deployed machines.
- Streamline workstation setup and configuration.
- Share drivers, scripts, and software updates.
- Reduce dependency on USB drives and cloud storage.
- Improve IT deployment and maintenance efficiency.


## Usage

1. Connect both devices to the same local network, e.g WiFi, Hospot.
2. Open Terminal in the folder containing the packages you intend to transfer.
3. Start the HTTP server:

   `python3 -m http.server 8080`. or `python -m http.server 8080` #run which python/python3 to know which runs on your machine.

4. Find the host IP address (macOS/windows/linux):

   `ipconfig getifaddr en0`. #Macos
   `ipconfig`      #windows
   `hostname -i`.  #linux

6. Access the packages from the new machine using a web browser to download:

   `http://HOST_IP:8080`

7. Press `Ctrl+C` to stop the server.

<img width="1204" height="629" alt="Screenshot 2026-12-30 at 14 29 27" src="https://github.com/user-attachments/assets/5154676c-d76d-4352-ba00-55cc2050aff6" />

## Requirements

- Python/3 on the host machine.
- Local network connectivity.
- Web browser on the receiving machine.
- No internet or external dependencies.

## Security

NOTE: Please use only on trusted, authorized workplace networks. HTTP transfers are unencrypted and unauthenticated. Firewall and network policies may restrict access.

## Objective

Simplify machine configuration, reduce deployment time, and improve everyday IT workflow efficiency.
