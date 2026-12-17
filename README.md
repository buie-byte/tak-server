# TAK Server Installation Guide (Ubuntu / Raspberry Pi)

A step-by-step guide to deploying a secure TAK Server on a Raspberry Pi running Ubuntu Server 22.04 with a lightweight GUI, including certificate setup, ATAK client configuration and remote access over ZeroTier.

> **Tested with:** TAK Server `5.8` · Raspberry Pi `4 Model B` (`4` GB RAM) · Ubuntu Server 22.04 LTS (64-bit)
> <!-- Replace the X values with the versions you actually tested. -->

---

## Prerequisites

Before you start, make sure you have:

**Hardware**
- Raspberry Pi 4 or 5 with **at least 4 GB RAM** (8 GB recommended)
- microSD card or USB SSD, **32 GB minimum** (SSD recommended for PostgreSQL performance)
- Reliable power supply and a wired or Wi-Fi network connection

**Software & accounts**
- Ubuntu Server 22.04 LTS (64-bit) flashed to your boot media ([Raspberry Pi Imager](https://www.raspberrypi.com/software/) works well)
- A free account on [tak.gov](https://tak.gov) to download the TAK Server package
- A [ZeroTier](https://www.zerotier.com/) account (only needed for Step 6)
- An Android device with ATAK installed, for testing the client connection

**Skills**
- Basic comfort with the Linux command line and SSH

---

## Installation Process

Follow the steps in order. Each guide ends with a quick check so you can confirm it worked before moving on.

| Step | Guide | What it covers |
|------|-------|----------------|
| 1 | [Initial Setup](docs/01-initial-setup.md) | First boot, updates, user setup and the lightweight GUI |
| 2 | [Dependencies](docs/02-dependencies.md) | Java, system limits and PostgreSQL |
| 3 | [TAK Server Install](docs/03-tak-server-install.md) | Downloading and installing the TAK Server package |
| 4 | [Certificate Generation](docs/04-certificate-gen.md) | Creating the CA, server and client certificates |
| 5 | [Final Configuration](docs/05-final-config.md) | Server configuration and ATAK client setup |
| 6 | [ZeroTier](docs/06-zerotier.md) | Secure remote access without port forwarding |

---

## Troubleshooting

| Problem | Things to check |
|---------|-----------------|
| TAK Server won't start | `sudo systemctl status takserver` and the logs in `/opt/tak/logs/`. Low RAM is a common cause on the Pi. |
| Can't reach the web UI on port 8443 | Confirm the admin certificate is imported into your browser and the firewall allows the port. |
| ATAK won't connect | Check that the client certificate and truststore were imported, and that the server address and port (8089) are correct. |
| PostgreSQL errors during install | Re-run the database setup from Step 2 and confirm the service is running. |

If you hit something not listed here, please [open an issue](../../issues) with your Pi model, TAK Server version and the relevant log output (remove any private details first).

---

## Security Notes

- **Never commit certificates, keys or truststores** (`.p12`, `.jks`, `.pem`, `.key`) to this or any public repository. The included `.gitignore` blocks the common ones.
- Change all default certificate passwords before using the server for anything real.
- The TAK Server package is distributed through tak.gov under its own terms and is **not** included in this repository. Download it yourself.

---

## Contributing

Corrections and improvements are welcome. Open an issue to report a problem or a pull request with a fix. If you tested on different hardware or a different TAK Server version, please mention it so the "Tested with" line can be updated.

---

## License & Disclaimer

This guide is released under the [MIT License](LICENSE).

This project is not affiliated with, endorsed by, or supported by the U.S. Department of Defense or the TAK Product Center. Use at your own risk.
