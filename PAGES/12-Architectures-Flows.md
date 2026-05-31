# 12 — Architectures & Flows

This page illustrates the differences between hosted virtualization (VMs) and container-based architectures, and shows common build/push/deploy flows.

## Hosted (VM) Architecture
```mermaid
flowchart TB
  H[Hardware]
  HV[Hypervisor\n(Hyper OS)]
  VL[Virtualization Layer]
  VM1[VM1\nGuest OS\nApp]
  VM2[VM2\nGuest OS\nApp]
  VMn[VMn\nGuest OS\nApp]
  H --> HV --> VL
  VL --> VM1
  VL --> VM2
  VL --> VMn
```

Notes:
- Each VM includes a full guest operating system.
- Stronger isolation, higher resource overhead and slower boot times.

## Containerized (Docker) Architecture
```mermaid
flowchart TB
  Infra[Infrastructure]
  HostOS[Host Operating System]
  CR[Container Runtime\n(Docker / containerd)]
  subgraph Apps[Containerized Applications]
    A1[App A]
    A2[App B]
    A3[App C]
  end
  Infra --> HostOS --> CR --> Apps
```

Notes:
- Containers share the host kernel; images are lightweight and start fast.
- Ideal for microservices and scalable deployments.

## Flow: Build → Push → Deploy
```mermaid
sequenceDiagram
  participant Dev
  participant CI
  participant Registry
  participant Prod

  Dev->>CI: push code
  CI->>CI: run tests
  CI->>CI: build image
  CI->>Registry: push image
  Prod->>Registry: pull image
  Prod->>Prod: run container
```

## Flow: Docker Compose / Local Dev
```mermaid
flowchart LR
  Code[Local Code]
  Build[Build Image]
  Compose[Docker Compose]
  Containers[Containers Running]

  Code --> Build --> Compose --> Containers
```

---

[← Back: Home](00-INTRO.md)
