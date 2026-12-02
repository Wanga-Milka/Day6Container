---
layout: post
title: "Docker Networking Under the Hood: Bridges, DNS, Isolation, and Compose"
date: 2026-12-02
categories: [docker, networking, cloud-engineering]
tags: [docker, bridge-network, dns, docker-compose, network-isolation]
---

After connecting a Python application to MySQL with Docker Compose, I wanted to look behind the scenes at how containers actually talk to each other. In this lab walkthrough, I explore Docker's default networks, test IP vs. hostname communication, inspect subnet and gateway details, connect and disconnect running containers, isolate traffic across networks, and connect everything back to Docker Compose.

## 1. What Is a Docker Network?

A Docker network is a virtual networking layer that connects containers and controls how they exchange traffic with each other, with the host machine, and with external networks. You can think of it like separate floors in a building: containers on the same floor can communicate directly, containers on different floors are separated by default, and port mapping (`-p`) acts like the front door letting outside traffic in.
<img width="711" height="186" alt="image" src="https://github.com/user-attachments/assets/1e2671e2-3a5c-4e4a-95bc-b70f276bd7cc" />

## 2. Default Bridge vs. Custom Bridge Networks

When you inspect networks on a Docker host (`docker network ls`), you see three built-in defaults—`bridge`, `host`, and `none`—alongside any project networks created by Docker Compose.

* **Default `bridge` network:** Standalone containers attach here automatically when no `--network` flag is specified. Containers share a subnet and can reach each other by IP address, but **automatic container-name DNS resolution is not enabled** by default (unless legacy `--link` flags are used).
* **Custom `bridge` network:** A user-defined bridge network (created with `docker network create --driver bridge <name>`) provides **automatic internal DNS name resolution** by container name or alias, stronger isolation from unrelated standalone containers, and the ability to dynamically connect or disconnect running containers without recreating them.

### What I Observed in My Tests

* **Pinging by IP on the default bridge:** Succeeded because both containers shared the default bridge subnet and could route packets directly to each other's IP address.
* **Pinging by name on the default bridge:** Failed with `ping: bad address 'container1'` because Docker's embedded DNS server does not resolve container names automatically on the default bridge.
* **Pinging by name on a custom bridge (`my-custom-network`):** Succeeded (`container2` resolved `container1` to `172.21.0.2` with 0% packet loss) because custom bridge networks enable Docker's embedded DNS resolver.

<img width="1206" height="62" alt="image" src="https://github.com/user-attachments/assets/0d73e93c-3480-4800-8bfd-4480c0ffed90" />

<img width="1206" height="64" alt="image" src="https://github.com/user-attachments/assets/18e0d034-e687-4419-9dd7-2abe0477d8bb" />

<img width="1290" height="289" alt="image" src="https://github.com/user-attachments/assets/06b8fd48-d849-4a9f-a070-55557e0ddae9" />



## 3. `host` and `none` Networks

Docker provides different network drivers so you can balance isolation, performance, and security depending on the workload:

* **`host` network:** Removes network isolation between the container and the Docker host (primarily supported on Linux). The container shares the host's network stack directly instead of getting an isolated network namespace or requiring port mapping.
* **`none` network:** Disables networking for the container aside from a loopback (`lo`) interface. It is useful for offline batch jobs, security-sensitive tasks, or custom networking setups where external and inter-container network access should be blocked.

## 4. How Internal DNS Works on Custom Networks

On user-defined networks, Docker runs an **embedded DNS server** that tracks containers attached to that network and maps their container names (and aliases) to their current IP addresses. When a container queries a hostname, Docker's internal DNS returns the matching IP dynamically—meaning if a container restarts and receives a new IP address, services referencing it by name continue to connect reliably without hardcoded IPs.

Inspecting `my-custom-network` with `docker network inspect` also gives visibility into the subnet (`172.21.0.0/16`), gateway (`172.21.0.1`), connected containers, and assigned IP addresses—which is invaluable when troubleshooting whether a connectivity issue is caused by missing network membership, wrong subnets, or DNS resolution.
<img width="951" height="850" alt="image" src="https://github.com/user-attachments/assets/30360021-fa67-4f1f-9ccb-6d0535a6024f" />


## 5. Attaching Containers to Multiple Networks

Running containers aren't locked into a single network forever. Using `docker network connect my-custom-network container3`, I attached an existing container (`container3`, already on `bridge` at `172.17.0.2`) to `my-custom-network` (receiving `172.21.0.4`), giving it **two network attachments** at once. Disconnecting it with `docker network disconnect` removed the `my-custom-network` interface and IP cleanly while keeping it on `bridge`.
<img width="1422" height="177" alt="image" src="https://github.com/user-attachments/assets/0b5a63f0-c9a7-4757-a100-7a840dcec1b2" />


## 6. Network Isolation and Why It Matters

When I placed `isolated-container` on a separate network (`isolated-network`) and tried to ping it from `container2` (on `my-custom-network`), the ping failed (`ping: bad address 'isolated-container'`). Because each custom network is a separate virtual network segment with its own DNS scope and no automatic routing between them, containers on different networks stay isolated.

In real-world application design, network isolation helps you:
* Keep databases, caches, and internal services off public-facing or frontend networks.
* Limit the blast radius ("lateral movement") if one container or service is compromised.
* Avoid hostname and traffic collisions across separate apps or environments.

## 7. How Docker Compose Uses Networking

When running `docker compose up` for a Python + MySQL project (`app` and `database`), Docker Compose automatically creates a project-scoped custom bridge network (such as `day4_default`) and attaches both services to it. Because it is a user-defined bridge network, Docker's internal DNS registers the `database` service name so the Python application can connect using `host="database"` on port `3306` without needing to look up or hardcode the MySQL container's dynamic IP address.

<img width="1422" height="853" alt="image" src="https://github.com/user-attachments/assets/ed8852be-f041-4c49-9dc8-af58805786f4" />


## Key Takeaways

* Always prefer custom bridge networks (or Docker Compose networks) over the default `bridge` network for multi-container apps so you get automatic DNS resolution and cleaner isolation.
* Use `docker network inspect` early when debugging connectivity to verify network membership, subnets, gateways, and IPs.
* Segment services across networks so sensitive components like databases are only reachable by the services that truly need them.
