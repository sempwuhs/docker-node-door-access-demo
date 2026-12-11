# Linux Docker Node.js starter: Secure Door Access Control

Grant building and room access with on-premise face recognition and anti-spoofing.

Secure Door Access Control, built on the FaceOnLive SDK, for Linux Docker (Node.js) developers who want something concrete to extend.

## Requirements

- Docker
- Node.js LTS
- The FaceOnLive liveness package or image

## About this use case

Access decisions depend on an enrolment list. Keep that list on the on-premise server and make the allow or deny call there, not in the browser or on the door panel.

## Project layout

```
docker-node-door-access-demo/
├── README.md
├── .gitignore
├── server.js
├── package.json
├── Dockerfile
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Highlights

- Turnstile and door controller integration
- 1:N identification against an enrolled staff list
- Fully on-premise, no cloud dependency
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux), written in JavaScript
- Includes a browser capture page in `frontend/` and a backend in JavaScript

## Quick start

1. Download the SDK files from [Face-Liveness-Detection-SDK-Linux releases](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux).
4. Start the on-premise SDK service on port 8093, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Pass the license key as an environment variable at run time, never bake it into the image.

## Security notes

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Related FaceOnLive SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Personal test project for the FaceOnLive SDK. The SDK itself is documented in [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux).
