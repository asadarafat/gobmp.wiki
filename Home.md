
# goBMP Wiki Home

Welcome to the **goBMP Wiki** — the companion documentation for [`[asadarafat/gobmp](https://github.com/asadarafat/gobmp)`](https://github.com/asadarafat/gobmp), a maintained and feature-enhanced fork of [`[sbezverk/gobmp](https://github.com/sbezverk/gobmp)`](https://github.com/sbezverk/gobmp).

> 🚨 This fork introduces **BMP-over-TLS (BMPS)** support based on [[draft-hmntsharma-bmp-over-tls](https://datatracker.ietf.org/doc/draft-hmntsharma-bmp-over-tls/02/)](https://datatracker.ietf.org/doc/draft-hmntsharma-bmp-over-tls/02/), enabling secure BGP monitoring across networks — a capability not present in the upstream repo.

---

## Wiki Contents

### Validating-BMP-over-TLS-with-GoBGP

A practical guide showing how to test the BMPS capability using a TLS-enabled setup with `GoBGP` and `stunnel`.

### Logs

Captured logs demonstrating successful BMP message transmission over TLS, with session negotiation, certificate verification, and route updates in action.

---

## What is goBMP?

**goBMP** is a Go-based implementation of the [[RFC 7854 - BGP Monitoring Protocol (BMP)](https://datatracker.ietf.org/doc/html/rfc7854)](https://datatracker.ietf.org/doc/html/rfc7854), designed to collect and parse BGP routing updates from routers via BMP.

It supports:

* Output to Kafka, NATS, stdout, or JSON files
* Full decoding of BGP attributes and NLRI
* TLS-secured BMP sessions (BMPS) — *fork-specific*
* Docker/Kubernetes-ready deployments

---

## 🔗 Repository

Explore the full source code and latest updates here:
[[asadarafat/gobmp GitHub Repo](https://github.com/asadarafat/gobmp)](https://github.com/asadarafat/gobmp)