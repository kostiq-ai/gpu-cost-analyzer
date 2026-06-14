# Security Policy

## Our Commitment

`gpu-cost-analyzer` is **read-only by design**. It:
- Never modifies your Kubernetes cluster or cloud resources
- Never transmits your data to external servers
- Runs entirely in your environment

## Reporting a Vulnerability

If you discover a security issue, please email security@kostiq.ai (or open a private security advisory on GitHub). Do not open a public issue for security vulnerabilities.

We aim to respond within 48 hours.

## Scope

This tool reads:
- Kubernetes metrics (via your kubeconfig, read-only)
- Cloud billing exports (local files you provide)

It writes only local report files. It makes no outbound network calls except to public pricing reference data (clearly documented).
