# Chapter 14: Operating System, Kernel & Sandboxing Security

> **Part:** Part IV — Systems, Hardware, Network & Cloud Security
> **Thesis:** Operating systems enforce architectural isolation through a trusted kernel; strong containment requires reducing ambient authority, reachable kernel mechanisms, and shared resources through privilege separation, syscall filtering, and carefully bounded virtualization.
> **Target Depth:** Graduate Textbook + Senior Security Engineering Reference (~4,600 words)
> **Prerequisites:** Chapter 1 (Saltzer–Schroeder Principles and TCB), Chapter 3 (Formal Models)
> **Sets Up:** Chapter 15 (Memory Safety), Chapter 16 (Hardware/TEEs), Chapter 18 (Containers/K8s), Chapter 19 (Embedded/Firmware)

---

A document-conversion service accepts a PDF and returns a thumbnail. Its worker exercises codecs, font parsers, filesystem operations, and kernel interfaces. Non-root execution removes some authority; containers change resource views. Neither ordinarily removes the host kernel from the enforcement boundary.

Ask **“Which operations can a compromised worker perform, which components enforce restrictions, and which assets remain reachable after one failure?”** Chapter 1's economy of mechanism, complete mediation, and least privilege become concrete here: constrain descriptors and credentials, separate parsing from authority, and match the TCB to the adversary. We assume arbitrary worker code execution, not merely rejected malformed input.

---

## 14.1 Kernel Protection & Privilege Separation

Kernel security starts below application authorization. Hardware restricts address translation and privileged instructions; the operating system converts those mechanisms into process, file, and device boundaries. Neither layer can compensate automatically for incorrect authority delegation.

### 14.1.1 Hardware Rings, Virtual Memory & Syscall Boundaries

**What.** On conventional x86-64 systems, applications execute at ring 3 and the kernel at ring 0; most operating systems do not use rings 1 and 2 for ordinary application isolation. AArch64 typically places applications at EL0, the kernel at EL1, and virtualization control at EL2. These are related privilege hierarchies, not identical naming schemes.

The MMU translates virtual addresses through page tables with access attributes: readable, writable, executable, and user-accessible. A process's address space isolates its private mappings from peer processes. Kernel mappings require supervisor privilege; configurations using kernel page-table isolation also reduce which kernel mappings exist while user code runs. TLB entries cache translations, making correct invalidation on permission changes and context switches part of the boundary.

**Why (Formal & Adversarial Lens).** The architectural invariant is that an unprivileged instruction cannot directly read or modify a supervisor-only page. A syscall deliberately crosses that boundary, making the kernel a deputy operating on attacker-controlled arguments. Correct translation does not establish correct authorization: a driver can copy validly addressed bytes into an undersized kernel buffer, or return uninitialized kernel memory through an otherwise legitimate read.

**How.** `SYSCALL` on x86-64 and `SVC` on AArch64 transfer execution to configured kernel entry points. The kernel validates lengths, copies data through appropriate user-access helpers, checks credentials, and dispatches the requested operation. `copy_from_user` handles user-memory access; it does not prove that the supplied length fits the destination. Snapshot attacker-controlled metadata once, validate the copied snapshot, then use that same snapshot. For lengths, establish `length <= destination_capacity` before copying and check arithmetic before allocating.

SMEP blocks supervisor instruction fetches from user pages; SMAP restricts supervisor data accesses to user pages unless explicitly enabled. ARM PAN similarly restricts privileged access to user mappings. These controls impede exploitation techniques, not ordinary kernel authorization defects.

**Edge Cases & Failure Modes.** Double-fetch bugs arise when a kernel validates a user-space length and later rereads a changed length. Pathname TOCTOU bugs arise when a checked name resolves to another object before use. Prefer object-bound handles and constrained resolution, such as Linux `openat2` with appropriate `RESOLVE_BENEATH` and symlink restrictions. Architectural page permissions do not imply resistance to speculative leakage; Chapter 16 treats Spectre, KPTI, and transient-execution assumptions separately.

---

### 14.1.2 Privilege Separation & Linux Capabilities

**What.** Privilege separation decomposes an exposed daemon into a low-authority worker and a small monitor that performs narrowly specified privileged operations. OpenSSH's privileged monitor and unprivileged processing model illustrate this approach; Chromium separates renderers from a broker with broader OS access. These architectures contain compromise rather than making parser RCE harmless.

Linux capabilities divide traditional root authority into named privileges carried in per-thread sets. They are **not** the object capabilities of Section 3.2.3: `CAP_DAC_OVERRIDE` supplies broad permission-bypass authority rather than a handle designating one specific file.

```mermaid
flowchart LR
    A["Untrusted peer / document"] -->|"TB-1: attacker-controlled bytes"| W
    subgraph Worker["Low-authority worker boundary"]
        W["Parser / renderer<br/>Dedicated UID; no capabilities"]
        F["Pre-opened input and output descriptors<br/>Seccomp + filesystem policy"]
        W --> F
    end
    subgraph Monitor["Minimal privileged monitor boundary"]
        M["Typed IPC dispatcher<br/>Length, state, identity checks"]
        K["Privileged operation<br/>Bound key or listening socket"]
        M --> K
    end
    W -->|"TB-2: bounded operation request"| M
    M -->|"Validated result / scoped descriptor"| W
    F -->|"TB-3: mediated syscall"| OS["Kernel + hardware TCB"]
```

**Why.** A compromised worker inherits everything it can access. The desired invariant is that worker compromise cannot manufacture monitor authority outside its protocol. A monitor exposing `open_arbitrary_path(path)` recreates the monolithic daemon's authority through IPC. A monitor exposing `sign_session_transcript(validated_session_id)` can enforce a narrower state machine, although an online signing oracle still needs rate and context restrictions.

**How.** Create listening sockets and acquire required secrets during trusted initialization. Drop supplementary groups, bounding-set privileges, effective/permitted/inheritable capabilities, and ambient capabilities as appropriate; switch to the dedicated UID/GID and verify the resulting state. Set `no_new_privs` before accepting attacker input. It prevents privilege gain through subsequent execution; it does not strip privileges already held. Close every descriptor not explicitly delegated. Enforce peer identity and request framing on IPC, never accept process-supplied identity fields as proof.

`CAP_SYS_ADMIN` authorizes a very broad collection of operations and is unsuitable as a routine container convenience. `CAP_BPF`, introduced in Linux 5.8, separates some BPF operations from that capability, but program types and attachment paths may require additional privileges such as `CAP_PERFMON` or `CAP_NET_ADMIN`. `CAP_DAC_OVERRIDE` bypasses many discretionary file checks, not every MAC policy.

**Edge Cases & Failure Modes.** Root inside a user namespace does not automatically possess capabilities in the initial namespace. Conversely, an inherited host descriptor can retain substantial authority after UID changes. Descriptor passing is delegation, not sanitization. Validate open modes and object type, avoid sharing sensitive mutable mappings, and test monitor behavior after worker authentication has completed: post-authentication inputs remain adversarial.

---

### 14.1.3 Mandatory Access Control (SELinux, AppArmor, Landlock)

**What.** Mandatory access control adds policy checks beyond discretionary UID/GID permissions. SELinux type enforcement labels subjects and objects, constraining operations through domain/type rules. AppArmor principally associates executable profiles with pathname-oriented access policy. Landlock is a stackable Linux Security Module through which an unprivileged process can irreversibly restrict itself and future children for supported operations.

| Mechanism | Policy identity | Deployment authority | Compromise containment | Important limitation |
|---|---|---|---|---|
| SELinux | Subject domains and object types | System policy administrator | Explicitly constrained domains, including selected UID 0 processes | Permissive domains and excessive policy grants defeat enforcement |
| AppArmor | Profiles and path-oriented rules | System policy administrator | Confines profiled tasks independently of ordinary DAC | Profile coverage, aliases, mount arrangements, and transitions need review |
| Landlock | Ruleset domains and filesystem objects | Task self-restriction with `no_new_privs` | Restricts handled operations even after user-space compromise | Supported ABI rights only; existing descriptors can retain access |

**Why.** A privileged user-space process can be constrained by an enforcing MAC policy, provided it cannot alter or escape that policy. That is a statement about authority within a trusted kernel, **not** protection against a compromised kernel. For Landlock, rights absent from `handled_access_fs` are generally outside that ruleset's filesystem restriction. An apparently read-only rule becomes misleading if the ruleset never handles file writes.

**How.** Establish a minimum supported ABI rather than silently deleting required protections. This self-contained helper requires Landlock ABI 3, handles its filesystem rights including truncation, and grants no pathname access. Pre-open the single input descriptor before calling it; the lab demonstrates both that delegated access and denial of new opens.

```c
// landlock.c
#define _GNU_SOURCE
#include <errno.h>
#include <linux/landlock.h>
#include <sys/prctl.h>
#include <sys/syscall.h>
#include <unistd.h>

int restrict_filesystem(void) {
    int abi = (int)syscall(SYS_landlock_create_ruleset, NULL, 0,
                          LANDLOCK_CREATE_RULESET_VERSION);
    if (abi < 3) { errno = ENOTSUP; return -1; }
    struct landlock_ruleset_attr attr = {
        .handled_access_fs = LANDLOCK_ACCESS_FS_EXECUTE |
            LANDLOCK_ACCESS_FS_WRITE_FILE | LANDLOCK_ACCESS_FS_READ_FILE |
            LANDLOCK_ACCESS_FS_READ_DIR | LANDLOCK_ACCESS_FS_REMOVE_DIR |
            LANDLOCK_ACCESS_FS_REMOVE_FILE | LANDLOCK_ACCESS_FS_MAKE_CHAR |
            LANDLOCK_ACCESS_FS_MAKE_DIR | LANDLOCK_ACCESS_FS_MAKE_REG |
            LANDLOCK_ACCESS_FS_MAKE_SOCK | LANDLOCK_ACCESS_FS_MAKE_FIFO |
            LANDLOCK_ACCESS_FS_MAKE_BLOCK | LANDLOCK_ACCESS_FS_MAKE_SYM |
            LANDLOCK_ACCESS_FS_REFER | LANDLOCK_ACCESS_FS_TRUNCATE
    };
    int fd = (int)syscall(SYS_landlock_create_ruleset, &attr,
                         sizeof(attr), 0);
    if (fd < 0) return -1;
    if (prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0) < 0) {
        int saved = errno; close(fd); errno = saved; return -1;
    }
    int result = (int)syscall(SYS_landlock_restrict_self, fd, 0);
    int saved = errno;
    close(fd);
    errno = saved;
    return result;
}
```

**Edge Cases & Failure Modes.** ABI 3 does not restrict newer network, device, or IPC rights. Negotiate required protections explicitly. Establish Landlock before creating worker threads; existing siblings do not automatically inherit it. Inventory existing descriptors. `LANDLOCK_RULE_PATH_BENEATH` grants require `O_PATH` object handles and rights compatible with the handled set; review writable directories and rename behavior. See the [kernel Landlock documentation](https://docs.kernel.org/userspace-api/landlock.html).

---

## 14.2 Containers, Sandboxing & eBPF Security

Containers assemble complementary controls. Namespaces define views, cgroups meter consumption, capabilities restrict privileged operations, and seccomp reduces reachable syscall families. None of these names alone identifies a complete security boundary.

### 14.2.1 Namespaces, Cgroups & Seccomp-BPF Filters

**What.** PID namespaces change process visibility; network namespaces separate interfaces, routes, and sockets; mount namespaces separate mount trees; user namespaces map identities and capability scope. Rootless containers reduce initial-namespace authority but still exercise kernel namespace and filesystem code. Cgroup v2 provides hierarchical CPU, memory, process-count, and I/O controls.

**Why.** Namespace membership is not an access-control proof. A writable host mount or runtime-control socket can bypass the intended view. Resource isolation is also a security property: a compromised parser can exhaust memory or spawn workers without stealing data. Combine `memory.max`, `pids.max`, `cpu.max`, bounded I/O, and externally enforced deadlines. A memory limit may terminate work; it does not guarantee predictable latency under host-wide contention.

**How.** Seccomp filters inspect syscall number, architecture, and scalar arguments through classic BPF, not general eBPF. They cannot dereference a pathname pointer. An OCI-style policy fragment expresses a deny-by-default worker budget; it is not the complete startup profile for an arbitrary dynamically linked application.

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "defaultErrnoRet": 1,
  "architectures": ["SCMP_ARCH_X86_64"],
  "syscalls": [
    {
      "names": ["read", "write", "close", "openat", "fstat", "newfstatat",
                "brk", "mmap", "mprotect", "munmap", "rt_sigaction",
                "rt_sigprocmask", "rt_sigreturn", "exit", "exit_group"],
      "action": "SCMP_ACT_ALLOW"
    },
    {"names": ["socket"], "action": "SCMP_ACT_KILL_PROCESS"}
  ]
}
```

The lab's C filter installs **after** dynamic loading and Landlock setup. It checks architecture first, rejects the x32 syscall-number range on x86-64, and terminates network-creation probes. Remaining unlisted syscalls return `EPERM`.

```c
// filter.c
#define _GNU_SOURCE
#include <errno.h>
#include <linux/audit.h>
#include <linux/filter.h>
#include <linux/seccomp.h>
#include <stddef.h>
#include <sys/prctl.h>
#include <sys/syscall.h>
#if !defined(__x86_64__)
#error "This filter targets native x86-64 Linux only"
#endif
#define ALLOW(n) BPF_JUMP(BPF_JMP | BPF_JEQ | BPF_K, SYS_##n, 0, 1), \
                 BPF_STMT(BPF_RET | BPF_K, SECCOMP_RET_ALLOW)
int restrict_syscalls(void) {
    struct sock_filter code[] = {
        BPF_STMT(BPF_LD | BPF_W | BPF_ABS,
                 offsetof(struct seccomp_data, arch)),
        BPF_JUMP(BPF_JMP | BPF_JEQ | BPF_K, AUDIT_ARCH_X86_64, 1, 0),
        BPF_STMT(BPF_RET | BPF_K, SECCOMP_RET_KILL_PROCESS),
        BPF_STMT(BPF_LD | BPF_W | BPF_ABS,
                 offsetof(struct seccomp_data, nr)),
        BPF_JUMP(BPF_JMP | BPF_JGE | BPF_K, 0x40000000U, 0, 1),
        BPF_STMT(BPF_RET | BPF_K, SECCOMP_RET_KILL_PROCESS),
        BPF_JUMP(BPF_JMP | BPF_JEQ | BPF_K, SYS_socket, 0, 1),
        BPF_STMT(BPF_RET | BPF_K, SECCOMP_RET_KILL_PROCESS),
        ALLOW(read), ALLOW(write), ALLOW(close), ALLOW(openat),
        ALLOW(fstat), ALLOW(newfstatat), ALLOW(brk), ALLOW(mmap),
        ALLOW(mprotect), ALLOW(munmap), ALLOW(rt_sigaction),
        ALLOW(rt_sigprocmask), ALLOW(rt_sigreturn),
        ALLOW(exit), ALLOW(exit_group),
        BPF_STMT(BPF_RET | BPF_K, SECCOMP_RET_ERRNO | EPERM)
    };
    struct sock_fprog program = {
        .len = (unsigned short)(sizeof(code) / sizeof(code[0])),
        .filter = code
    };
    if (prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0) < 0) return -1;
    return prctl(PR_SET_SECCOMP, SECCOMP_MODE_FILTER, &program);
}
```

**Edge Cases & Failure Modes.** `mprotect` allowance does not enforce W^X; `read` and `write` apply to all suitable retained descriptors. This post-initialization filter denies `execve`; an execution wrapper needs loader allowances. Multithreaded installation requires checked synchronization, such as `SECCOMP_FILTER_FLAG_TSYNC`. User notification adds a trusted broker and pointer-race risks, not automatic safe pathname authorization. See the [kernel seccomp documentation](https://docs.kernel.org/userspace-api/seccomp_filter.html).

---

### 14.2.2 Kernel Attack Surface & eBPF Verification/Enforcement

**What.** eBPF permits constrained programs to run at kernel hooks. The verifier uses abstract interpretation to track register types, numeric ranges, pointer provenance, stack initialization, and helper-call preconditions. Modern kernels support bounded loops and other verified iteration mechanisms; “BPF forbids all loops” is obsolete as a general description.

**Why.** The intended guarantee is that accepted programs satisfy the verifier's safety model and terminate under supported constraints. This is conditional on correctness of the verifier, helper contracts, interpreter, JIT, and kernel implementation. It is not a proof that a program enforces sensible authorization, cannot leak allowed data, or consumes negligible resources. Range-analysis defects can turn apparently bounded accesses into kernel out-of-bounds primitives. CVE-2021-3490 illustrates the consequences of incorrect ALU32 bounds tracking.

**How.** Disable unprivileged BPF loading where unnecessary, constrain privileged loaders, and allow only reviewed program types and attachments. Treat loader credentials and writable BPF maps as policy-administration authority. BPF LSM programs attach to security hooks and can return denials at enforcement points. Tetragon offers observability and selected enforcement mechanisms; deployments must identify the actual hook and policy. Falco commonly uses eBPF to collect events and evaluate detection rules, but an alert is not automatically synchronous prevention.

**Edge Cases & Failure Modes.** Lost events, insufficient buffer space, and userspace collector failure create monitoring gaps. An enforcement decision must happen before the protected effect, not after a userspace alert. A malicious privileged loader can replace trusted policy, while a compromised kernel can subvert both monitoring and enforcement. Pin kernel, agent, and policy versions; exercise deny paths and telemetry loss independently. Keep defensive BPF in the TCB inventory rather than calling it “outside” the kernel merely because its source is small.

---

### 14.2.3 User-Space Kernels & MicroVMs (gVisor, Firecracker, Kata)

**What.** gVisor's Sentry implements a Linux-compatible system API in user space, preventing workloads from directly choosing most host syscall arguments. Filesystem access is mediated through a Gofer and configured descriptor paths. Firecracker runs a guest kernel using KVM and a deliberately constrained VMM/device model. Kata Containers integrates container workflows with VM-backed boundaries; the selected hypervisor, guest agent, and shared-resource configuration determine the actual TCB.

| Isolation choice | Workload's immediate boundary | Host-facing trusted mechanisms | Operational trade-off | Residual concern |
|---|---|---|---|---|
| Processes | Address spaces and credentials | Shared kernel syscall implementation | Fast startup and native compatibility | Direct reachable kernel bugs |
| Containers | Namespaces, cgroups, policy | Shared kernel and runtime | High density; packaging compatibility | Kernel escape and unsafe mounts |
| gVisor | Sentry system API | Sentry, Gofer, restricted host interfaces | Compatibility and syscall-heavy I/O costs | Sentry compromise plus host path; shared hardware |
| Firecracker microVMs | Guest kernel and virtual devices | KVM, VMM, jailer, host kernel | Guest memory and lifecycle overhead | VMM/KVM bugs; management and snapshots |
| Full VMs | Guest OS and virtual hardware | Hypervisor and configured device backends | Broad OS support; more device complexity | Emulation, passthrough, shared hardware |

**Why.** A sandbox changes which attacker inputs reach trusted code. gVisor substitutes a system API implementation; a VM substitutes virtual hardware interfaces and a guest kernel. A guest-kernel compromise need not imply host compromise. This is a different failure boundary from a conventional container, where kernel compromise is already host-TCB compromise. Neither option proves noninterference as defined in Section 3.2.1.

**How.** Benchmark realistic CI and AI-code workloads for startup, syscall, storage, and memory costs. Run Firecracker through its jailer with dedicated credentials, seccomp, cgroups, and protected API sockets. Apply host egress filtering. Treat snapshots as trusted inputs; do not clone credentials or randomness state. Compare the [gVisor security model](https://gvisor.dev/docs/architecture_guide/security/) and [Firecracker design](https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md), not just marketing claims.

**Edge Cases & Failure Modes.** Passing a host directory, management socket, GPU, or network credential through a strong VM boundary can defeat the asset boundary without a hypervisor exploit. gVisor configurations such as direct filesystem access and host networking alter exposed host mechanisms. Isolation strength is configuration-specific, not a monotonic ranking inferred from product names. Chapter 18 covers Kubernetes scheduling, admission, and tenant policy that must accompany these runtime choices.

---

## 14.3 Virtualization & Hypervisor Security

Virtualization moves some enforcement below the guest kernel. It does not remove host device drivers, management interfaces, shared caches, or the operational obligation to patch the host.

### 14.3.1 Type-1/Type-2 Hypervisors, IOMMU & DMA Protection

**What.** Type-1 hypervisors execute directly on the platform; type-2 implementations rely on a host operating system. KVM complicates this classroom distinction: virtualization support resides in Linux, while QEMU or another VMM supplies userspace device models. For security, enumerate components and authority rather than relying on the category.

Second-stage page translation, such as EPT or ARM stage-2 translation, bounds guest CPU memory accesses. An IOMMU, including Intel VT-d, separately translates and restricts device DMA.

**Why.** A malicious guest can submit malformed virtio descriptors, queue lengths, and device commands. Bounds checks in the VMM must constrain guest-supplied addresses to guest-owned mappings. A bug in an emulated device can yield VMM execution; the VMM's host authority then determines whether that becomes host compromise. QEMU's historical VENOM floppy-controller vulnerability, CVE-2015-3456, demonstrates why unused emulated devices still matter.

**How.** Remove unnecessary devices, restrict VMM privileges and descriptors, patch host kernel and emulation components, and separate management networks. For PCIe passthrough, use verified IOMMU isolation groups, interrupt remapping, and safe device-reset behavior. Reject configurations that require unsafe no-IOMMU operation. A dedicated device assignment is not secure if peer devices can issue transactions outside their intended domain.

**Edge Cases & Failure Modes.** An IOMMU cannot correct privileged host software deliberately mapping sensitive memory into a device domain. Inadequate PCIe ACS isolation, firmware defects, and stale device state across reassignment need assessment. Shared GPU drivers and device backends can enlarge the TCB substantially. Boot-time DMA exposure and firmware trust belong with Chapter 16; constrained embedded buses and update lifecycles continue in Chapter 19.

---

### 14.3.2 Cross-VM Side Channels & Resource Contention

**What.** Separate page tables prevent direct architectural reads, but tenants can still influence and observe shared caches, execution units, memory bandwidth, and scheduling. Last-level cache timing and SMT sibling contention can reveal activity without an access-control violation. Kernel Samepage Merging (KSM) deduplicates equal pages, creating observable sharing and copy-on-write behavior.

**Why.** Isolation of addresses does not imply isolation of observations. Section 3.2.1 provides the formal noninterference vocabulary; here the engineering issue is whether timing, contention, or deduplication results count as low-observable outputs. A tenant can infer another tenant's activity even when it never obtains the victim's virtual address.

**How.** Disable cross-trust-domain memory deduplication where confidentiality requires it. Use dedicated hosts or cores for stronger threat models, restrict SMT sharing, and consider Linux core scheduling to avoid concurrent execution of incompatible security domains on sibling threads. Cache allocation and bandwidth controls can reduce interference, but require workload-specific measurement. Apply platform microcode and kernel mitigations with an explicit transient-execution threat model.

**Edge Cases & Failure Modes.** Core scheduling does not partition the LLC or eliminate historical cache state. Disabling SMT does not eliminate all cross-core channels. Deduplication savings may be substantial, and dedicated capacity may cost more than workload owners expect; document that trade-off rather than claiming universal elimination. Availability guarantees also require host reserve capacity: per-guest limits cannot create memory bandwidth or CPU time that an oversubscribed platform does not possess.

---

### 14.3.3 OS Hardening Benchmarks & Immutable Operating Systems

**What.** CIS-style benchmarks turn platform expectations into auditable configuration checks. Immutable operating systems separate a read-only executable base from explicitly writable state. `dm-verity` checks block integrity against a Merkle-tree root hash; atomic A/B updates stage a new system image in an inactive slot before switching boot selection.

**Why.** Read-only mounts impede ordinary persistence but do not establish authenticity. A verity root hash controlled by the attacker authenticates the attacker's image perfectly. The trust chain must authenticate the expected root hash through signed boot metadata or an equivalent protected update mechanism. Integrity is not confidentiality, and a trusted image may still contain a vulnerable kernel.

**How.** Version the benchmark profile, resolve exceptions per workload, and test actual enforcement. Build signed images, validate verity metadata, provision rollback protection where required, and keep mutable logs, queues, and application data off the executable base. Test power loss at each A/B transition, including download, verification, boot selection, health assessment, and rollback. Readiness must establish the new image's essential service invariants, not merely that its PID exists.

**Edge Cases & Failure Modes.** Writable overlays can shadow immutable binaries; unattended fallback can restore a signed but vulnerable image. A/B layouts provide recovery structure, not anti-rollback by themselves. `dm-verity` verifies stored blocks on access; it is not a general defense against corruption of already-resident kernel-managed memory. Dirty Pipe makes that distinction concrete. Chapter 16 develops verified boot and attestation, while Chapter 19 applies update safety to intermittently connected firmware devices.

---

## 14.4 Case Study, Lab & Research Frontier

Containment claims should survive both a reconstructed historical failure and a local test that distinguishes denied access from a broken application.

### 14.4.1 Case Study: Dirty Pipe (CVE-2022-0847) & Container Escape Chains

**What.** Dirty Pipe allowed an unprivileged Linux process with read access to a file to modify its cached contents through pipe operations, even when ordinary file writes were forbidden. Max Kellermann's [original disclosure](https://dirtypipe.cm4all.com/) identifies exploitability from Linux 5.8 and fixes in 5.16.11, 5.15.25, and 5.10.102. Distribution backports require vendor-specific verification; version-number comparison alone is insufficient.

**Why (Incident Reconstruction).** A reused `pipe_buffer` could retain `PIPE_BUF_FLAG_CAN_MERGE` when a page-cache reference was installed without initializing its flags. A later pipe write incorrectly appended into that file-backed page. The invariant “pipe writes affect pipe-owned storage, not read-only file data” failed inside the trusted kernel. It was not a missing application permission check and did not require winning the Dirty COW race.

**How (Mechanism & Remediation).** Conceptually, the attacker prepares reusable pipe buffers, obtains a file-page reference through `splice`, and writes into the pipe. Restrictions matter: the target must be readable, the overwrite cannot begin on a page boundary or cross one, and the file cannot be enlarged. Changes affect the page cache and may be ephemeral unless other activity causes writeback. A privileged consumer can nevertheless observe and act on corrupted cached bytes before reboot.

A container escape chain additionally requires a consequential target: a shared host-backed file, executable, or trusted configuration visible to the compromised tenant and consumed across the intended boundary. Root in one container is not automatically host root. Conversely, shared backing pages make “read-only bind mount” an inadequate defense against this kernel bug. Patch and reboot into the corrected host kernel; narrow unnecessary `splice` access and shared mounts as additional controls, not substitutes for repair.

**Edge Cases & Failure Modes.** Immutable flags and read-only media did not restore the violated cache ownership invariant. Disk hashes alone can miss transient cached corruption. This lab does not execute Dirty Pipe or install a vulnerable kernel; its goal is to verify containment mechanisms safely, not mutate privileged files.

---

### 14.4.2 Engineering Lab: Sandboxing an Untrusted Parser with Seccomp-BPF & Landlock

**What.** Build a deliberately vulnerable parser and test explicit post-compromise operations. The required environment is native x86-64 Linux, Linux 6.2+ with Landlock enabled, development headers, and a C compiler. On macOS use a disposable Linux VM; a container uses its VM or host kernel and cannot enable missing Landlock support itself.

**Why.** A crash is not evidence of containment. Separate a valid parsing control, a retained-input-descriptor control, a denied new file open, a denied syscall, and a forbidden network operation. The probes model worker compromise without constructing a code-execution payload.

**How — Setup.** Save `landlock.c` and `filter.c` above beside this program as `sandbox.c`. Run as an ordinary user without secrets, extra descriptors, or elevated capabilities.

```c
// sandbox.c
#define _GNU_SOURCE
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/syscall.h>
#include <unistd.h>
int restrict_filesystem(void);
int restrict_syscalls(void);

int main(int argc, char **argv) {
    if (argc != 4) return 2; /* INPUT, PRIVATE_FILE, baseline/sandbox */
    int input = open(argv[1], O_RDONLY | O_CLOEXEC);
    if (input < 0) return 2;
    if (strcmp(argv[3], "baseline") != 0) {
        if (restrict_filesystem() < 0 || restrict_syscalls() < 0) {
            perror("sandbox setup"); return 2;
        }
    }
    char data[128];
    ssize_t n = read(input, data, sizeof(data));
    if (n < 1) return 2;
    if (data[0] == 'O') {
        int fd = open(argv[2], O_RDONLY);
        int saved = errno;
        if (fd >= 0) close(fd);
        printf("open=%d errno=%d\n", fd, fd < 0 ? saved : 0);
    } else if (data[0] == 'T') {
        int r = (int)syscall(SYS_ftruncate, input, 0);
        printf("truncate=%d errno=%d\n", r, r < 0 ? errno : 0);
    } else if (data[0] == 'N') {
        int fd = socket(AF_INET, SOCK_STREAM, 0);
        if (fd >= 0) close(fd);
    } else {
        char field[8];
        memcpy(field, data, (size_t)n); /* Deliberate overflow bug. */
        if (write(STDOUT_FILENO, field, (size_t)n) != n) return 2;
    }
    close(input);
    return 0;
}
```

```bash
mkdir -p work
printf 'private\n' > work/private
printf 'ok\n' > work/valid
printf 'OPEN\n' > work/open
printf 'TRUNCATE\n' > work/truncate
printf 'NETWORK\n' > work/network
cc -std=c11 -O0 -Wall -Wextra sandbox.c filter.c landlock.c -o sandbox
./sandbox work/valid work/private sandbox
./sandbox work/open work/private baseline
./sandbox work/open work/private sandbox
./sandbox work/truncate work/private sandbox
./sandbox work/network work/private sandbox
```

**Verification.** Valid input returns `ok`; baseline opening succeeds. Sandboxed opening returns `-1` with `EACCES` from Landlock, while the disallowed `ftruncate` returns `EPERM` from seccomp. Network creation terminates with `SIGSYS`; typical shells report status 159, but inspect the actual signal rather than assuming portable shell text. Check fixture hashes remain unchanged. Test oversized input only in the disposable lab: containment does not repair the stack overflow. Chapter 15 supplies the memory-safety repair workflow.

**Edge Cases & Failure Modes.** Setup failure must exit before parsing. The helper intentionally preserves the already-open input FD; adding a writable or privileged inherited descriptor changes the claim. A library upgrade may introduce post-setup syscalls: investigate each denial rather than widening to a default-allow profile. The baseline mode is instructional only and must not be exposed in a production service.

---

### 14.4.3 MS Exercises & PhD Open Problems

**What.** The exercises translate mechanism names into falsifiable containment properties. The research problems ask which parts of those properties can be established compositionally rather than rediscovered through incidents.

**Why.** A sandbox proof excluding the monitor, shared devices, or configuration does not establish the deployed system's security. Use Chapter 1's property-assumption pairs and Chapter 3's models to state exactly what an attacker controls and observes.

**How — MS Applied & Analytical Exercises.**

1. **Privilege-Separated TLS Proxy:** Design a proxy with untrusted request workers, TLS key access, a listening socket, and upstream routing. Specify monitor messages, worker descriptors, capability sets, and rejection behavior. Explain whether TLS termination belongs in the worker and what a compromised signer client can request.
2. **Filter Evaluation:** Trace the C filter's jumps for native `read`, `socket`, a wrong architecture, and an x32-numbered syscall. Explain why allowing `openat` cannot express a filename allowlist.
3. **Escape-Chain Analysis:** Given a rootless container, readable host-backed executable, and vulnerable shared kernel, enumerate the additional prerequisites for Dirty Pipe to affect a host principal. Contrast this with a patched microVM guest.
4. **Availability Experiment:** Set memory and process-count budgets for parallel parser jobs. Measure successful throughput, denied allocations, and host responsiveness; distinguish predictable job failure from cross-tenant denial of service.

**How — PhD Open Research Problems.**

1. **Verifier Soundness:** Construct a machine-checked eBPF verifier model covering signed/unsigned arithmetic, state pruning, helper contracts, and JIT refinement. Evaluate proofs against real kernel changes and previously vulnerable instruction sequences.
2. **Microkernel Scalability:** Study how seL4-style verified isolation composes with multicore scheduling, device drivers, and high-throughput IPC. Identify precisely which performance optimization adds unverified shared state to the security argument.
3. **Capability-Native Systems:** Design revocable, attenuated resource delegation across processes and devices using the object-capability model of Section 3.2.3. Compare authority reachability and recovery costs with Linux credentials and namespace-scoped capabilities.

**Edge Cases & Failure Modes.** Benchmarking one benign workload cannot establish adversarial resource isolation. Report unsupported hardware, unverified drivers, and model exclusions explicitly. A formally verified mechanism and an operationally correct configuration are separate evidence obligations.

---

## Key Takeaways

- **Treat arbitrary worker execution as the starting adversary:** Minimize retained credentials, descriptors, mappings, and reachable kernel mechanisms rather than trusting parser correctness.
- **Apply Chapter 1's TCB discipline concretely:** Privilege separation works only when the monitor's IPC protocol cannot recreate ambient root authority.
- **Compose distinct controls:** Namespaces define views, cgroups bound resources, MAC restricts operations, and seccomp narrows syscalls; none independently proves complete isolation.
- **Choose failure boundaries, not product labels:** User-space kernels and microVMs alter host exposure, but shared mounts, management APIs, devices, and hardware remain consequential.
- **Separate architecture from observations:** Page-table isolation does not establish noninterference against timing or contention; Chapter 16 develops those threats.
- **Verify negative and positive behavior:** Require successful valid work, explicit denial evidence, fail-closed setup, patched kernels, and honest treatment of unsupported runtime checks.
