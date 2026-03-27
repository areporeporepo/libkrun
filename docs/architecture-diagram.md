# libkrun Architecture Diagram & Ecosystem Guide

## 1. High-Level Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        HOST APPLICATIONS                                 │
│                                                                          │
│   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────────────┐    │
│   │  crun     │   │ krunkit  │   │  muvm    │   │ Custom C/Rust App│    │
│   │(container │   │(macOS VM │   │(Asahi    │   │  (via libkrun.h) │    │
│   │ runtime)  │   │ launcher)│   │ Linux)   │   │                  │    │
│   └─────┬─────┘   └────┬─────┘   └────┬─────┘   └────────┬─────────┘    │
│         │              │              │                   │              │
│         └──────────────┴──────────────┴───────────────────┘              │
│                                    │                                     │
│                            C API (libkrun.h)                             │
│                                    │                                     │
├────────────────────────────────────┼─────────────────────────────────────┤
│                              libkrun                                     │
│  ┌─────────────────────────────────┴──────────────────────────────────┐  │
│  │                        VMM (Virtual Machine Monitor)               │  │
│  │                                                                    │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌─────────────────────────┐  │  │
│  │  │   vCPU       │  │   Memory     │  │   Device Manager        │  │  │
│  │  │   Threads    │  │   Manager    │  │   (MMIO / Port I/O)     │  │  │
│  │  │              │  │   (vm-memory)│  │                         │  │  │
│  │  └──────┬───────┘  └──────────────┘  └───────────┬─────────────┘  │  │
│  │         │                                        │                │  │
│  │  ┌──────┴───────┐                    ┌───────────┴─────────────┐  │  │
│  │  │  Platform    │                    │     Virtio Devices      │  │  │
│  │  │  Abstraction │                    │                         │  │  │
│  │  │              │                    │  ┌─────┐ ┌─────┐       │  │  │
│  │  │  ┌────────┐  │                    │  │ fs  │ │ net │       │  │  │
│  │  │  │  KVM   │  │                    │  └─────┘ └─────┘       │  │  │
│  │  │  │(Linux) │  │                    │  ┌─────┐ ┌─────┐       │  │  │
│  │  │  └────────┘  │                    │  │ blk │ │vsock│       │  │  │
│  │  │  ┌────────┐  │                    │  └─────┘ └─────┘       │  │  │
│  │  │  │  HVF   │  │                    │  ┌─────┐ ┌─────┐       │  │  │
│  │  │  │(macOS) │  │                    │  │ gpu │ │ snd │       │  │  │
│  │  │  └────────┘  │                    │  └─────┘ └─────┘       │  │  │
│  │  └──────────────┘                    │  ┌─────┐ ┌─────┐       │  │  │
│  │                                      │  │console│ │ rng │      │  │  │
│  │                                      │  └─────┘ └─────┘       │  │  │
│  │                                      │  ┌───────┐ ┌───────┐   │  │  │
│  │                                      │  │balloon│ │ input │   │  │  │
│  │                                      │  └───────┘ └───────┘   │  │  │
│  │                                      └─────────────────────────┘  │  │
│  │                                                                    │  │
│  │  ┌────────────────┐  ┌────────────────┐  ┌─────────────────────┐  │  │
│  │  │  Architecture  │  │    Polly       │  │    Kernel/SMBIOS    │  │  │
│  │  │  x86_64       │  │  (Event Loop)  │  │    cmdline, tables  │  │  │
│  │  │  aarch64      │  │                │  │                     │  │  │
│  │  │  riscv64      │  │                │  │                     │  │  │
│  │  └────────────────┘  └────────────────┘  └─────────────────────┘  │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                          │
├──────────────────────────────────────────────────────────────────────────┤
│                          HOST KERNEL                                     │
│         ┌──────────────────────────────────────────────────┐            │
│         │    KVM (Linux)  /  HVF (macOS)  /  SEV  /  TDX  │            │
│         └──────────────────────────────────────────────────┘            │
├──────────────────────────────────────────────────────────────────────────┤
│                          GUEST VM                                        │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  libkrunfw (kernel + initrd)                                       │  │
│  │  ┌──────────────────────────────────────────────────────────────┐  │  │
│  │  │  Guest Kernel (Linux)                                        │  │  │
│  │  │  ┌──────────┐  ┌───────────┐  ┌─────────┐  ┌────────────┐  │  │  │
│  │  │  │ virtio   │  │ virtio    │  │ TSI or  │  │ Guest      │  │  │  │
│  │  │  │ drivers  │  │ fs (9p)   │  │ virtio  │  │ Userspace  │  │  │  │
│  │  │  │          │  │           │  │ net     │  │ (Process)  │  │  │  │
│  │  │  └──────────┘  └───────────┘  └─────────┘  └────────────┘  │  │  │
│  │  └──────────────────────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
```

## 2. Ecosystem Diagram (2026-2028 Context)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     CLOUD-NATIVE VIRTUALIZATION ECOSYSTEM                    │
│                                                                             │
│  ┌─────────────────────────────┐    ┌────────────────────────────────────┐  │
│  │     ORCHESTRATION LAYER     │    │     CONFIDENTIAL COMPUTING         │  │
│  │                             │    │                                    │  │
│  │  ┌───────────┐ ┌─────────┐ │    │  ┌──────────┐  ┌──────────────┐   │  │
│  │  │Kubernetes │ │OpenShift│ │    │  │ AMD SEV  │  │ Intel TDX    │   │  │
│  │  │           │ │(Multi-  │ │    │  │ SEV-ES   │  │              │   │  │
│  │  │           │ │ tenant) │ │    │  │ SEV-SNP  │  │              │   │  │
│  │  └─────┬─────┘ └────┬────┘ │    │  └─────┬────┘  └──────┬───────┘   │  │
│  │        │            │      │    │        │              │            │  │
│  └────────┼────────────┼──────┘    │  ┌─────┴──────────────┴──────┐    │  │
│           │            │           │  │ libkrun-sev / libkrun-tdx │    │  │
│           ▼            ▼           │  └─────────────┬─────────────┘    │  │
│  ┌────────────────────────────┐    └────────────────┼────────────────────┘  │
│  │   CONTAINER RUNTIME LAYER  │                     │                       │
│  │                            │                     │                       │
│  │  ┌────────┐  ┌──────────┐ │                     │                       │
│  │  │ Podman │  │  Docker  │ │                     │                       │
│  │  └───┬────┘  └────┬─────┘ │                     │                       │
│  │      │            │       │                     │                       │
│  │      ▼            ▼       │                     │                       │
│  │  ┌────────────────────┐   │                     │                       │
│  │  │    OCI Runtime     │   │                     │                       │
│  │  │                    │   │                     │                       │
│  │  │  ┌──────┐ ┌─────┐ │   │                     │                       │
│  │  │  │ crun │ │runc │ │   │                     │                       │
│  │  │  │+krun │ │     │ │   │                     │                       │
│  │  │  └──┬───┘ └─────┘ │   │                     │                       │
│  │  └─────┼──────────────┘   │                     │                       │
│  └────────┼──────────────────┘                     │                       │
│           │                                        │                       │
│           ▼                                        ▼                       │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                         ★ libkrun ★                                  │  │
│  │              Lightweight VMM Library (C API)                          │  │
│  │                                                                      │  │
│  │  Features: microVM boot, virtio devices, GPU passthrough,            │  │
│  │  TSI networking, multi-arch (x86_64, aarch64, riscv64)              │  │
│  └──────────────────────────┬───────────────────────────────────────────┘  │
│                             │                                              │
│           ┌─────────────────┼──────────────────────┐                       │
│           ▼                 ▼                       ▼                       │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────────┐            │
│  │  libkrunfw   │  │     KVM      │  │  HVF (macOS)          │            │
│  │  (kernel +   │  │   (Linux)    │  │  Hypervisor Framework │            │
│  │  firmware)   │  │              │  │                       │            │
│  └──────────────┘  └──────────────┘  └───────────────────────┘            │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    RELATED PROJECTS                                  │   │
│  │                                                                     │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────────────┐   │   │
│  │  │ krunkit  │  │  muvm    │  │Kata      │  │ Cloud Hypervisor  │   │   │
│  │  │(macOS VM │  │(Asahi   │  │Containers│  │ (Intel, shared   │   │   │
│  │  │launcher) │  │Linux    │  │(alt VM   │  │  heritage w/     │   │   │
│  │  │          │  │gaming)  │  │isolation)│  │  libkrun)        │   │   │
│  │  └──────────┘  └──────────┘  └──────────┘  └───────────────────┘   │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────────────────────┐  │   │
│  │  │Firecracker│ │ QEMU    │  │ rust-vmm (shared component lib) │  │   │
│  │  │(Amazon,  │  │(general │  │ vm-memory, kvm-ioctls,          │  │   │
│  │  │ ancestor)│  │ purpose)│  │ kvm-bindings, ...               │  │   │
│  │  └──────────┘  └──────────┘  └──────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 3. Mermaid Diagrams (for rendering tools)

### 3a. Component Architecture

```mermaid
graph TB
    subgraph "Host Applications"
        crun["crun<br/>(container runtime)"]
        krunkit["krunkit<br/>(macOS VM launcher)"]
        muvm["muvm<br/>(Asahi Linux gaming)"]
        custom["Custom App<br/>(C/Rust via libkrun.h)"]
    end

    subgraph "libkrun Library"
        api["C API Layer<br/>(libkrun.h)"]

        subgraph "VMM Core"
            vcpu["vCPU Threads"]
            mem["Memory Manager<br/>(vm-memory)"]
            devmgr["Device Manager<br/>(MMIO / Port I/O)"]
            polly["Polly<br/>(Event Loop)"]
        end

        subgraph "Virtio Devices"
            fs["virtio-fs"]
            net["virtio-net"]
            blk["virtio-block"]
            vsock["virtio-vsock"]
            gpu["virtio-gpu"]
            snd["virtio-snd"]
            console["virtio-console"]
            rng["virtio-rng"]
            balloon["virtio-balloon"]
            input["virtio-input"]
        end

        subgraph "Platform Layer"
            kvm["KVM<br/>(Linux)"]
            hvf["HVF<br/>(macOS)"]
        end

        subgraph "Architecture Support"
            x86["x86_64"]
            arm["aarch64"]
            riscv["riscv64"]
        end
    end

    subgraph "Guest VM"
        fw["libkrunfw<br/>(kernel + firmware)"]
        gkernel["Guest Linux Kernel"]
        tsi["TSI Networking"]
        gprocess["Guest Process"]
    end

    crun --> api
    krunkit --> api
    muvm --> api
    custom --> api
    api --> vcpu
    api --> mem
    api --> devmgr
    devmgr --> fs & net & blk & vsock & gpu & snd & console & rng & balloon & input
    vcpu --> kvm & hvf
    vcpu --> x86 & arm & riscv
    kvm --> fw
    hvf --> fw
    fw --> gkernel
    gkernel --> tsi
    gkernel --> gprocess
```

### 3b. Ecosystem & Evolution (2026-2028)

```mermaid
graph TB
    subgraph "Orchestration (2026-2028)"
        k8s["Kubernetes"]
        ocp["OpenShift<br/>(Multi-tenant)"]
        serverless["Serverless / FaaS"]
    end

    subgraph "Container Runtimes"
        podman["Podman"]
        docker["Docker"]
        crio["CRI-O"]
    end

    subgraph "OCI Runtimes"
        crun["crun + krun handler"]
        runc["runc"]
        kata["Kata Containers"]
        youki["youki"]
    end

    subgraph "Confidential Computing"
        sev["AMD SEV/SEV-SNP"]
        tdx["Intel TDX"]
        cca["Arm CCA"]
        attestation["Remote Attestation"]
    end

    subgraph "★ libkrun Variants ★"
        libkrun["libkrun<br/>(core)"]
        libkrunsev["libkrun-sev"]
        libkruntdx["libkrun-tdx"]
        libkrunefi["libkrun-efi"]
        libkrunnitro["libkrun-awsnitro"]
    end

    subgraph "Companion Projects"
        libkrunfw["libkrunfw<br/>(kernel + initrd)"]
        krunkit2["krunkit"]
        muvm2["muvm"]
    end

    subgraph "Shared Heritage"
        rustvmm["rust-vmm<br/>(vm-memory, kvm-ioctls)"]
        firecracker["Firecracker<br/>(Amazon)"]
        cloudhv["Cloud Hypervisor<br/>(Intel)"]
        crosvm["crosvm<br/>(ChromeOS)"]
    end

    subgraph "Hardware"
        kvmmod["KVM (Linux)"]
        hvfmod["HVF (macOS)"]
    end

    k8s --> crio
    ocp --> crio
    podman --> crun
    docker --> runc
    crio --> crun & kata
    crun --> libkrun

    sev --> libkrunsev
    tdx --> libkruntdx
    attestation --> libkrunsev & libkruntdx

    libkrunsev --> libkrun
    libkruntdx --> libkrun
    libkrunefi --> libkrun
    libkrunnitro --> libkrun

    libkrun --> libkrunfw
    libkrun --> kvmmod & hvfmod
    libkrun --> rustvmm

    firecracker --> rustvmm
    cloudhv --> rustvmm
    crosvm -.-> libkrun

    krunkit2 --> libkrun
    muvm2 --> libkrun
```

### 3c. Networking Modes

```mermaid
graph LR
    subgraph "Mode 1: TSI (Transparent Socket Impersonation)"
        app1["Guest App"] -->|"socket calls"| tsi["TSI Layer<br/>(in-kernel)"]
        tsi -->|"vsock"| vmm1["VMM Proxy<br/>(libkrun)"]
        vmm1 -->|"native sockets"| host1["Host Network"]
    end

    subgraph "Mode 2: virtio-net"
        app2["Guest App"] -->|"socket calls"| gstack["Guest TCP/IP Stack"]
        gstack -->|"virtio-net"| vmm2["VMM<br/>(libkrun)"]
        vmm2 -->|"passt/gvproxy"| host2["Host Network"]
    end
```

## 4. Data Flow Diagram

```
                    ┌─────────────────────────┐
                    │    Host Application      │
                    │    (e.g., crun)           │
                    └────────────┬──────────────┘
                                 │
                    1. krun_create_ctx()
                    2. krun_set_vm_config(vcpus, ram)
                    3. krun_set_root("/path/to/rootfs")
                    4. krun_set_exec("/bin/myapp", args, env)
                    5. krun_start_enter()
                                 │
                                 ▼
                    ┌─────────────────────────┐
                    │      libkrun VMM        │
                    │                         │
                    │  1. Load kernel from    │
                    │     libkrunfw           │
                    │  2. Setup guest memory  │
                    │  3. Configure virtio    │
                    │     devices             │
                    │  4. Create vCPU threads │
                    │  5. Enter VM            │
                    └────────────┬──────────────┘
                                 │
                    ┌────────────┴──────────────┐
                    │                           │
                    ▼                           ▼
          ┌──────────────┐            ┌──────────────┐
          │  KVM / HVF   │            │ Device I/O   │
          │  (CPU virt)  │            │ (virtio)     │
          └──────┬───────┘            └──────┬───────┘
                 │                           │
                 ▼                           ▼
          ┌──────────────────────────────────────┐
          │           GUEST VM                    │
          │                                      │
          │   libkrunfw kernel boots             │
          │         │                            │
          │         ▼                            │
          │   init process sets up environment   │
          │         │                            │
          │         ▼                            │
          │   exec("/bin/myapp")                 │
          │         │                            │
          │   App runs with:                     │
          │   - Host filesystem via virtio-fs    │
          │   - Network via TSI or virtio-net    │
          │   - Console via virtio-console       │
          │   - GPU via virtio-gpu (optional)    │
          └──────────────────────────────────────┘
```

## 5. AI Image Generation Prompts

Use the following prompts with DALL-E, Midjourney, or similar tools to generate visual architecture diagrams:

### Prompt 1: Technical Architecture Diagram
```
Create a clean, professional software architecture diagram for "libkrun",
a lightweight virtual machine monitor library. Show these layers from top
to bottom:

Top layer: "Host Applications" boxes labeled "crun", "krunkit", "muvm",
"Podman" connected down to a "C API (libkrun.h)" bar.

Middle layer: Inside a large box labeled "libkrun VMM", show:
- "vCPU Threads" connected to "KVM (Linux)" and "HVF (macOS)"
- "Memory Manager"
- A grid of "Virtio Devices": fs, net, block, vsock, gpu, sound, console
- "Architecture Support": x86_64, aarch64, riscv64

Bottom layer: "Guest VM" containing "libkrunfw kernel", "Guest Process",
"TSI Networking"

Use a blue and white color scheme, clean lines, rounded rectangles,
sans-serif font. Technical diagram style, not cartoon.
White background, high resolution.
```

### Prompt 2: Ecosystem Map
```
Create a wide ecosystem map diagram showing "libkrun" at the center,
connected to surrounding technologies in a radial layout:

Center: Large "libkrun" node with subtitle "Lightweight VMM Library"

Connected above: "Kubernetes", "OpenShift", "Podman" (orchestration)
Connected left: "crun", "Kata Containers" (container runtimes)
Connected right: "AMD SEV-SNP", "Intel TDX" (confidential computing)
Connected below: "Firecracker", "Cloud Hypervisor", "rust-vmm" (heritage)
Connected bottom-left: "KVM", "HVF" (hypervisors)
Connected bottom-right: "libkrunfw", "krunkit", "muvm" (companion projects)

Variants shown as smaller nodes near center: "libkrun-sev", "libkrun-tdx",
"libkrun-efi"

Use modern tech diagram style with gradient nodes, subtle shadows,
connecting lines with arrows. Dark background with glowing nodes.
Color-code by category: blue=orchestration, green=runtimes,
red=security, purple=heritage, orange=companions.
```

### Prompt 3: Multi-Tenancy & OpenShift Context (2026-2028)
```
Create a diagram showing how libkrun enables secure multi-tenant
container isolation in OpenShift/Kubernetes:

Show a Kubernetes cluster with multiple tenant namespaces.
Each tenant's pods use "crun + libkrun" instead of traditional runc.
Each pod runs inside a lightweight microVM with hardware-level isolation.

Layer structure:
1. "OpenShift / Kubernetes" at top
2. "CRI-O" container runtime interface
3. "crun with krun handler"
4. "libkrun" creating microVMs
5. Multiple small VM boxes each containing one container workload
6. "KVM + SEV-SNP/TDX" providing hardware isolation between tenants

Arrows show: Tenant A's containers cannot access Tenant B's memory.
Label: "Hardware-enforced isolation via microVMs"

Clean, professional infographic style. White background.
Use lock icons near the security boundaries.
```

## 6. Key Architectural Insights

### Why libkrun matters for multi-tenancy (OpenShift context):

1. **Traditional containers** share a kernel - a vulnerability in one container can compromise neighbors
2. **libkrun microVMs** give each container its own kernel in a lightweight VM (boots in milliseconds)
3. **Confidential computing** (SEV-SNP, TDX) encrypts VM memory so even the hypervisor can't read it
4. **crun integration** means existing container workflows work unchanged - just swap the runtime
5. **TSI networking** avoids the overhead of a full virtual NIC, keeping performance close to native

### Evolution timeline:

| Year | Milestone |
|------|-----------|
| 2020 | libkrun initial release (Red Hat / Sergio Lopez) |
| 2021 | crun integration, TSI networking |
| 2022 | GPU support (virtio-gpu), macOS HVF support |
| 2023 | SEV-SNP support, muvm for Asahi Linux |
| 2024 | TDX support, RISC-V, EFI boot, audio/input |
| 2025 | Matured ecosystem, OpenShift integration paths |
| 2026+ | Multi-tenant confidential containers at scale |

### How it all ties together:

```
Developer writes containerized app
        │
        ▼
Podman / OpenShift deploys it
        │
        ▼
CRI-O / Podman selects crun as OCI runtime
        │
        ▼
crun detects "krun" handler in container config
        │
        ▼
crun calls libkrun C API to create a microVM
        │
        ▼
libkrun loads libkrunfw kernel, sets up virtio devices
        │
        ▼
KVM (+ optional SEV-SNP/TDX) runs the microVM
        │
        ▼
Container workload runs inside isolated VM
with near-native performance via TSI + virtio-fs
```
