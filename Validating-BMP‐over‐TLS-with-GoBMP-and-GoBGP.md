## Introduction

This lab environment demonstrates a secure BGP Monitoring Protocol (BMP) deployment using [GoBGP](https://github.com/osrg/gobgp) and [GoBMP](https://github.com/openbmp/gobmp), with TLS encryption enabled via [stunnel](https://www.stunnel.org/). The purpose is to validate BMP-over-TLS (BMPS) functionality, as proposed in [IETF draft-hmntsharma-bmp-over-tls](https://datatracker.ietf.org/doc/draft-hmntsharma-bmp-over-tls/), in which BMP messages are transported securely over TLS.

[Containerlab](https://containerlab.dev) is used to instantiate the environment, providing a lightweight and reproducible testbed. The topology includes:

* A GoBGP container that emits BMP messages
* An `stunnel` proxy that wraps BMP messages with TLS
* A GoBMP container that receives the secured BMP stream

TLS certificates are mounted into both containers. In this configuration, **only the client (`stunnel`) presents a certificate**, which the server (`GoBMP`) validates using a shared CA. This setup implements **one-way TLS authentication**, a common approach where the server does not present a certificate back to the client.

---

## Topology Overview

The environment comprises two Linux containers connected via a virtual Ethernet interface (`eth1`). Traffic flows from GoBGP to GoBMP through a secured TLS session established using `stunnel`.

### Topology YAML Definition

```yaml
name: gobmp-tls
topology:
  nodes:
    gobmp:
      kind: linux
      image: ghcr.io/asadarafat/gobmp:v1.0.4-alpha-tls
      binds:
        - configs/gobmp-startup.sh:/opt/gobmp-startup.sh:rw
        - certs/ca.crt:/ca.crt
        - certs/server.crt:/client.crt
        - certs/server.key:/client.key
      exec:
        - 'bash /opt/gobmp-startup.sh'

    gobgp-stunnel:
      kind: linux
      image: ghcr.io/asadarafat/gobgp-stunnel:v3.37.0
      binds:
        - configs/gobgp-stunnel-startup.sh:/opt/gobgp-stunnel-startup.sh:rw
        - certs/ca.crt:/etc/stunnel/ca.crt
        - certs/server.crt:/etc/stunnel/server.crt
        - certs/server.key:/etc/stunnel/server.key
        - configs/stunnel.conf:/etc/stunnel/stunnel.conf
        - configs/gobgp-bmp-test.conf:/etc/gobgp/gobgp-bmp-test.conf
      exec:
        - 'bash /opt/gobgp-stunnel-startup.sh'

  links:
    - endpoints: [ gobmp:eth1, gobgp-stunnel:eth1 ]
```

---

### `gobmp` – TLS-Enabled BMP Receiver

The `gobmp` container runs GoBMP with support for BMPS. It listens for encrypted BMP messages on port `7001` and optionally mirrors traffic to port `5050`.

* **Image**: `ghcr.io/asadarafat/gobmp:v1.0.4-alpha-tls`
* **IP Address**: `10.1.1.101`
* **Startup Script**:

  ```bash
  #!/bin/bash
  sudo ip addr add 10.1.1.101/23 dev eth1
  ```

**Bind Mounts**:

```yaml
- configs/gobmp-startup.sh:/opt/gobmp-startup.sh:rw
- certs/ca.crt:/ca.crt
- certs/server.crt:/client.crt
- certs/server.key:/client.key
```

Although the file names `client.crt` and `client.key` are used, GoBMP operates as the **server** and uses the mounted `ca.crt` to **verify the certificate presented by the TLS client** (`stunnel`).

---

### `gobgp-stunnel` – BMP Sender with TLS Proxy

This container includes both GoBGP and `stunnel`. GoBGP sends unencrypted BMP messages to a local port, which are then wrapped in TLS and forwarded to GoBMP.

* **Image**: `ghcr.io/asadarafat/gobgp-stunnel:v3.37.0`
* **IP Address**: `10.1.1.102`
* **Startup Script**:

  ```bash
  #!/bin/bash
  sudo ip addr add 10.1.1.102/23 dev eth1
  ```

**Bind Mounts**:

```yaml
- configs/gobgp-stunnel-startup.sh:/opt/gobgp-stunnel-startup.sh:rw
- certs/ca.crt:/etc/stunnel/ca.crt
- certs/server.crt:/etc/stunnel/server.crt
- certs/server.key:/etc/stunnel/server.key
- configs/stunnel.conf:/etc/stunnel/stunnel.conf
- configs/gobgp-bmp-test.conf:/etc/gobgp/gobgp-bmp-test.conf
```

**stunnel.conf**:

```ini
foreground = yes
debug = 7
output = /dev/stdout

[BMPS]
client = yes
accept = 0.0.0.0:5001
connect = 10.1.1.101:7001
cert = /etc/stunnel/server.crt
key  = /etc/stunnel/server.key
CAfile = /etc/stunnel/ca.crt
verify = 2
requireCert = yes
sslVersionMin = TLSv1.3
sslVersionMax = TLSv1.3 
ciphersuites = TLS_AES_256_GCM_SHA384:TLS_AES_128_GCM_SHA256
```

In this configuration, `stunnel` operates as a **TLS client**, receiving BMP from GoBGP on port `5001` and securely forwarding it to GoBMP at `10.1.1.101:7001`. Certificate verification is enforced using `ca.crt`.

---

### GoBGP Configuration

```toml
[global.config]
  as = 65000
  router-id = "192.0.2.1"

[[bmp-servers]]
[bmp-servers.config]
  address = "127.0.0.1"
  port = 5001
  route-monitoring-policy = "all"

[[neighbors]]
[neighbors.config]
  neighbor-address = "192.0.2.99"
  peer-as = 65001
```

GoBGP is configured to emit BMP messages to `127.0.0.1:5001`, which `stunnel` listens on and proxies to GoBMP over TLS.

---

### Network Connectivity

The two containers are connected via a virtual Ethernet interface:

```yaml
links:
  - endpoints: [ gobmp:eth1, gobgp-stunnel:eth1 ]
```

* `gobmp` address: `10.1.1.101`
* `gobgp-stunnel` address: `10.1.1.102`

IP addresses are configured using the provided startup scripts.

---

### Summary

| Container        | Role                       | IP Address   | Notes                                            |
| ---------------- | -------------------------- | ------------ | ------------------------------------------------ |
| `gobmp`          | BMP-over-TLS receiver      | `10.1.1.101` | Validates client cert using `ca.crt`             |
| `gobgp-stunnel`  | GoBGP + TLS proxy (client) | `10.1.1.102` | Wraps BMP with TLS via `stunnel`                 |
| TLS Certificates | One-way TLS authentication | Shared       | Identical cert/key/CA used (no server-side auth) |

---

## Deployment

This section outlines the deployment and startup procedure for the Containerlab-based BMP-over-TLS environment.

### Deploying the Topology

To deploy the topology, run the following command:

```bash
containerlab deploy -t gobmp-tls.clab.yml
```

Alternatively, the deployment can be initiated using the Containerlab VS Code Extension.

---

### Starting GoBMP

Access the `gobmp` container via SSH using the default credentials (`admin` / `admin`):

```bash
ssh admin@clab-gobmp-tls-gobmp
```

Launch GoBMP with TLS support:

```bash
./gobmp --dump console \
        --tls-port 7001 \
        --tls-cert client.crt \
        --tls-key client.key \
        --tls-ca ca.crt \
        --v=7
```

This starts GoBMP in foreground mode, displaying real-time logs for incoming BMP messages.

---

### Starting `stunnel`

Access the `gobgp-stunnel` container:

```bash
ssh admin@clab-gobmp-tls-gobgp-stunnel
```

If not already running, start `stunnel` using the mounted configuration:

```bash
stunnel /etc/stunnel/stunnel.conf
```

---

### Starting GoBGP

In the same container (`gobgp-stunnel`), launch GoBGP in the background:

```bash
gobgpd -f /etc/gobgp/gobgp-bmp-test.conf &
```

This allows continued use of the session for subsequent route simulation.

---

### Simulating Route Announcements

Execute the following commands to inject routes into the GoBGP RIB:

```bash
gobgp global rib add 30.30.30.0/24 -a ipv4
gobgp global rib add 31.30.30.0/24 -a ipv4
gobgp global rib add 32.30.30.0/24 -a ipv4
```

---

### Observing BMP Messages

If GoBMP is running with `--dump console`, incoming BMP updates will be printed in JSON format. Example output:

```json
{
  "peer_ip": "0.0.0.0",
  "peer_asn": 65000,
  "timestamp": "2025-07-12T21:10:29Z",
  "prefix": "31.30.30.0",
  "prefix_len": 24,
  "origin": "incomplete",
  "nexthop": "0.0.0.0",
  "is_ipv4": true
}
```

---

### Inspecting Encrypted Traffic

Using Containerlab’s VS Code Extension or CLI access, encrypted TLS packets on port `7001` can be inspected using VS Code Extension packet capture tools. Presence of TLS handshake and application data confirms successful session establishment.

For those interested in analyzing the traffic in detail, a sample packet capture is available:

[Packet-Capture](https://github.com/asadarafat/gobmp/blob/TLS-feature-dev/containerlab/gobmp-tls-part01.pcapng)

This file provides visibility into the TLS negotiation, including certificate exchange, cipher suite selection, and encrypted BMP data transfer.

---

Let me know if you'd like to add a `Wireshark` filter example or screenshot for validation.
### Deployment Walkthrough Video
The complete deployment procedure—including topology bring-up, container initialization, BMP route injection, and TLS traffic inspection—is demonstrated in the following video:

▶️ Watch the GoBMP TLS deployment walkthrough

https://github.com/user-attachments/assets/b71ab49f-5f28-4251-b953-68f32b51b341


This video supplements the written steps with a visual reference to validate expected behavior at each stage of the setup.

