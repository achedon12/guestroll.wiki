<p align="center">
  <img src="https://github.com/achedon12/guestroll/raw/develop/docs/assets/social.png" alt="Guestroll: every guest's photos, in one place" width="100%">
</p>

**Guestroll** is self-hosted QR-code photo sharing for weddings and parties: guests scan a QR
code, their phone's camera opens, and every photo lands in the hosts' private album. No app,
no account, one Docker command.

```bash
docker run -d --name guestroll -p 3000:3000 -v guestroll-data:/data \
  -e ADMIN_PASSWORD='choose-a-long-password' -e PUBLIC_URL='https://photos.example.com' \
  ghcr.io/achedon12/guestroll:latest
```

> This wiki documents Guestroll **v0.11.0**, the latest release. [Older versions](Versions)

## Guide

- **[Getting started](Getting-started)**
- **[Admin guide](Admin-guide)**
- **[Photo library sync](Photo-library-sync)**
- **[Customization](Customization)**
- **[Deployment](Deployment)**
- **[Configuration](Configuration)**
- **[Security](Security)**
- **[Stability promise](Stability-promise)**

## Reference

- **[HTTP API](HTTP-API)**
- **[Architecture](Architecture)**
- **[Development](Development)**
- **[Design notes](Design-prompt)**

## Elsewhere

- [Website](https://achedon12.github.io/guestroll/), the same documentation with search
- [Docker Hub](https://hub.docker.com/r/achedon12/guestroll)
- [The tour on YouTube](https://youtu.be/MEuvBB-wVI8)
- [Changelog](https://github.com/achedon12/guestroll/blob/develop/CHANGELOG.md)
