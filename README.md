# secure-chat-devsecops

A TLS-secured chat server and client written in Python, used to practise DevSecOps. Building security checks into how the project is tested, packaged and delivered.

The application was built as part of my [Python for Cybersecurity](https://github.com/Agneta-mkng/Python-for-Cybersecurity) learning repo (socket programming topic).   
This repo takes the finished server and client and adds the DevOps practices around them.

> **Demo project.**   
The login (`Bob` / `pass123`) is a demo credential for local testing. Run this only on machines you own.

## What the application does

- Newline-delimited messages, with input validation (length, encoding, empty and non-printable messages)
- Login with a limited number of attempts
- TLS on the server, using a certificate the client verifies (certificate and hostname verification stay on)
- Limits on resource use: client cap, idle timeout and rate limiting
- A client that connects over TLS, logs in and chats

## Status

| Area | Status |
|---|---|
| Server: validation, limits, login, TLS | Done |
| Secure client: TLS login and chat, failed-login handling | Done |
| Password hashing (currently a demo dictionary) | Planned |
| Automated tests | Planned |
| Docker image (non-root, minimal, key mounted at run time) | Planned |
| CI: lint, tests, secret scanning, image scanning | Planned |
| Private CA instead of a self-signed certificate | Planned |

## Security rules for this repo

- The private key and certificates are never committed or copied into an image. `certs/` and `*.key` are in `.gitignore` and `.dockerignore`.
- The client never disables certificate or hostname verification.
- Any port published by Docker is bound to `127.0.0.1` only.

## Certificate setup (self-signed, for local use)

From the folder where you run the server:

```bash
mkdir -p certs
openssl req -x509 -newkey rsa:2048 \
-nodes -keyout certs/server.key -out certs/server.crt \
-days 365 -subj "/CN=localhost" \
-addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

## Planned DevSecOps work

1. Hash the stored passwords.
2. Write automated tests for the server's behaviour (client cap, login limit, rate limit).
3. Package the server in a Docker image, with the key mounted from outside.
4. Add CI that runs linting, the tests, secret scanning and image scanning.
5. Test the container from outside with my port scanner and banner grabber (own machine only), and record what they show.

## Containerising the server.
- The image builds from a Dockerfile:   
`FROM python:3.12-slim`,  
`WORKDIR /app`,   
`COPY server.py .`,   
`CMD ["python", "server.py"]`.  

- When run without the certificate and key, the container stopped with `FileNotFoundError` at `load_cert_chain`. The certificate and key are not inside the image.
- Run with my `certs/` folder mounted read-only at `/app/certs` (`-v "$(pwd)/certs:/app/certs:ro"`), the server started and `docker ps` listed the container as running.
- Run from a different folder, the same mount command gave the same `FileNotFoundError`. Run from the repo folder, it worked.
- Without `-t`, no "Server is listening" line appeared. With `-t` it did. 

## Errors I hit
- `docker build` without the final `.`: "requires 1 argument".
- A build that failed with `network is unreachable` during a network lag; the same command succeeded on retry.
- `docker --rm hello-world` without `run`: "unknown flag".
- The wrong package name (`docker-cli`) made apt pick Ubuntu's `docker.io` and report conflicts.



