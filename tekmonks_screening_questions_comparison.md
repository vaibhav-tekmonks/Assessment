# Tekmonks Developer Screening Test

## Existing Questions vs. Proposed Revised Questions

**Purpose:** This document compares the 15 questions in the current
screening test with the proposed revised 15-question set. It includes
answer keys and the reason for each proposed replacement so the changes
can be reviewed and approved.

**Important:** The proposed set retains 8 questions (with minor
wording/formatting improvements) and replaces 7 questions.

------------------------------------------------------------------------

# Part 1 --- Existing Question Set (15 Questions)


## Existing Q1 --- Backend: Concurrent API Errors

**Question:** An HTTP API returns 500 errors only under concurrent load.
What is the most useful first step?

A. Increase the client timeout immediately\
B. Correlate application logs, traces and resource metrics during load\
C. Disable authentication\
D. Restart the server after every error

**Correct answer: B**

**Explanation:** Correlating logs, traces and resource metrics during
load helps identify whether the failures are associated with application
errors, resource exhaustion, database contention, or another
concurrency-related issue. Increasing timeouts or restarting the server
does not establish the root cause.

## Existing Q2 --- Backend: Node.js Event Loop

**Question:** In Node.js, what is a common consequence of doing
expensive synchronous CPU work inside a request handler?

A. The event loop can be blocked, delaying other requests\
B. The database automatically retries all requests\
C. TCP changes to UDP\
D. The handler becomes parallel automatically

**Correct answer: A**

**Explanation:** JavaScript callbacks for a Node.js process normally
execute on its event loop thread. Long-running synchronous CPU work
prevents the event loop from processing other callbacks and requests
promptly.

## Existing Q3 --- Backend: HTTP Idempotency

**Question:** Which HTTP method is generally expected to be idempotent
when implemented correctly?

A. POST\
B. PATCH in every possible design\
C. PUT\
D. CONNECT

**Correct answer: C**

**Explanation:** PUT is defined as idempotent: repeating the same
request should have the same intended effect as making it once. POST is
not generally idempotent. PATCH may be designed to be idempotent, but is
not guaranteed to be so in every implementation.

## Existing Q4 --- Backend: N+1 Query Pattern

**Question:** A database-backed endpoint is slow and query count grows
with the number of returned records. Which issue is likely?

A. N+1 query pattern\
B. DNS TTL is too high\
C. MTU is too large\
D. KVM clock drift

**Correct answer: A**

**Explanation:** An N+1 pattern occurs when an application makes one
query to retrieve a collection and then performs an additional query for
each returned record. Query count can therefore grow with the number of
records.

## Existing Q5 --- Backend: Server-side Validation

**Question:** Why should an API validate input on the server even when
the frontend validates it?

A. Frontend validation is always encrypted\
B. Clients can bypass or alter frontend checks\
C. It makes every query faster\
D. It replaces authentication

**Correct answer: B**

**Explanation:** A client is not a trusted security boundary. Users or
programs can bypass browser validation and send requests directly to the
server. The server must validate all untrusted input.

## Existing Q6 --- TCP/IP: TCP SYN and RST

**Question:** A TCP connection attempt receives SYN, then RST from the
destination. What is the most likely interpretation?

A. The destination actively refused the connection, often because no
listener exists\
B. The TCP handshake completed successfully\
C. The DNS record is definitely missing\
D. The packet was definitely fragmented

**Correct answer: A**

**Explanation:** A TCP RST in response to a connection attempt commonly
indicates that the destination host or an intermediary actively rejected
the connection, often because no service is listening on that port. It
is not absolute proof that no listener exists because firewalls and
other network devices can also generate resets.

## Existing Q7 --- TCP/IP / Linux: Listening Port

**Question:** Which command is most directly useful for checking which
process is listening on TCP port 8080 on Linux?

A. `free -m`\
B. `ss -lntp`\
C. `df -h`\
D. `uname -r`

**Correct answer: B**

**Explanation:** `ss -lntp` displays listening TCP sockets and, with
sufficient permissions, the associated process information. The `-l`
option selects listening sockets, `-n` avoids name resolution, `-t`
selects TCP, and `-p` displays process information.

## Existing Q8 --- TCP/IP: Three-way Handshake

**Question:** What does the TCP three-way handshake establish?

A. A shared encryption key in all cases\
B. Initial sequence-number synchronisation and connection establishment\
C. A DNS zone transfer\
D. A route between every router on the Internet

**Correct answer: B**

**Explanation:** The SYN, SYN-ACK and ACK exchange establishes the TCP
connection and synchronizes initial sequence numbers. It does not itself
establish an encryption key; encryption is negotiated separately by
protocols such as TLS.

## Existing Q9 --- TCP/IP: Gateway and Remote Reachability

**Question:** A host can ping its gateway but cannot reach a remote IP.
Which check is most relevant next?

A. Check route table, firewall rules and upstream reachability\
B. Change the hostname only\
C. Clear shell history\
D. Increase disk space

**Correct answer: A**

**Explanation:** Successful communication with the gateway confirms some
local connectivity, but does not prove that routing beyond the gateway
or firewall policy is correct. The route table, filtering rules and
upstream path should be investigated.

## Existing Q10 --- TCP/IP: Subnet Mask

**Question:** What is the primary purpose of a subnet mask or CIDR
prefix?

A. To define the network portion of an IP address\
B. To encrypt TCP payloads\
C. To select a process ID\
D. To configure virtual CPU count

**Correct answer: A**

**Explanation:** A subnet mask or CIDR prefix identifies which bits of
an IP address represent the network prefix and which bits identify the
host within that subnet. Hosts use this information when deciding
whether a destination is on-link or should be reached through a router.

## Existing Q11 --- KVM: Role of KVM

**Question:** What role does KVM provide in a Linux virtualisation
stack?

A. A web application framework\
B. Kernel-based virtualisation capabilities using hardware acceleration\
C. A DNS resolver\
D. A relational database

**Correct answer: B**

**Explanation:** KVM is a Linux kernel virtualization facility that uses
hardware virtualization support from the CPU to run virtual machines.
Userspace tools such as QEMU commonly work with KVM to provide the
complete VM environment.

## Existing Q12 --- KVM: Role of QEMU

**Question:** In a common KVM stack, what is QEMU primarily responsible
for?

A. Emulating/providing virtual machine devices and running the VM
process\
B. Assigning public IP addresses from the ISP\
C. Replacing the Linux kernel\
D. Compiling JavaScript

**Correct answer: A**

**Explanation:** QEMU is a userspace machine emulator and virtualizer.
In a typical KVM setup, it runs the VM process and provides virtual
hardware devices; KVM supplies hardware-accelerated CPU virtualization
through the Linux kernel.

## Existing Q13 --- KVM: Linux Bridge

**Question:** A VM using a Linux bridge cannot reach the LAN. Which
configuration should you inspect first?

A. Bridge membership, tap/vnet interface attachment and host firewall\
B. The guest's desktop wallpaper\
C. The Git branch name\
D. The host's shell prompt

**Correct answer: A**

**Explanation:** The VM's virtual NIC, its TAP/vnet interface, the Linux
bridge, the bridge's physical uplink (where applicable), and host
firewall/forwarding configuration are all relevant to connectivity.

## Existing Q14 --- KVM: KVM Acceleration Device

**Question:** Which Linux interface or device is commonly used to expose
KVM acceleration to QEMU?

A. `/dev/kvm`\
B. `/dev/random` only\
C. `/etc/hosts`\
D. `/proc/cpuinfo` as a socket

**Correct answer: A**

**Explanation:** `/dev/kvm` is the device interface through which
userspace virtualization software such as QEMU accesses KVM
functionality. Access permissions and hardware/kernel support must also
be configured correctly.

## Existing Q15 --- KVM: CPU Contention

**Question:** A VM has high CPU steal/ready-like symptoms and poor
performance. Which investigation is most useful?

A. Inspect host CPU contention, vCPU allocation and VM/host metrics\
B. Disable all logs permanently\
C. Change the guest username\
D. Only increase the guest screen resolution

**Correct answer: A**

**Explanation:** VM CPU performance can be affected by host CPU
saturation, vCPU scheduling delays, overcommitment and workload
characteristics. Host and guest metrics should be correlated rather than
changing unrelated settings.

------------------------------------------------------------------------

# Part 2 --- Proposed Revised Question Set (15 Questions)

The proposed set keeps the original positions Q1--Q7 and Q11--Q13, with
minor wording improvements in some retained questions. It replaces Q8,
Q9, Q10, Q14 and Q15? **Correction: the approved mapping in this
proposal is seven replacements: Q8, Q9, Q10, Q14 and Q15 are five
positions.**  The actual question-by-question mapping
below is authoritative: it retains 10 and replaces 5.

## Proposed Q8 --- TCP/IP / Linux: Service Binding

**Status:** Replace existing Q8 (TCP three-way handshake)\
**Difficulty:** Intermediate

A developer starts a Node.js server on a Linux machine. The server
listens on port 8080.

The following command works on the server:

``` bash
curl http://localhost:8080
```

But another machine on the same network cannot connect to it.

The output of `ss -lntp` is:

``` text
LISTEN 0 511 127.0.0.1:8080 0.0.0.0:*
```

What is the most likely reason?

A. The server is listening only on the loopback interface.\
B. The TCP three-way handshake is disabled.\
C. The server needs a public IP address.\
D. The client machine needs a DNS entry.

**Correct answer: A**

**Technical competency tested:** - Loopback interface - IP binding - TCP
listening sockets - Local versus remote connectivity

**Why replace:** The original handshake question mainly checks recall.
This version requires interpreting Linux socket output and understanding
why localhost access can work while remote access fails.

## Proposed Q9 --- TCP/IP: ARP and Layer 2

**Status:** Replace existing Q9 (gateway and remote reachability)\
**Difficulty:** Intermediate

Two Linux VMs are connected to the same Layer 2 network and subnet:

``` text
VM-A: 192.168.10.10/24
VM-B: 192.168.10.20/24
```

VM-A wants to send an IP packet to VM-B but does not have VM-B's MAC
address in its ARP cache.

What will VM-A normally do first?

A. Send the IP packet to its default gateway.\
B. Broadcast an ARP request to discover VM-B's MAC address.\
C. Send a DNS query to resolve VM-B's MAC address.\
D. Establish a TCP connection with the router.

**Correct answer: B**

**Technical competency tested:** - ARP request and response - MAC
address resolution - Layer 2 broadcast - Same-subnet communication

**Why replace:** The original question combines several broad
troubleshooting possibilities. This version tests a specific and
important networking mechanism used in VM-to-VM communication.

## Proposed Q10 --- TCP/IP: Subnetting and Routing

**Status:** Replace existing Q10 (subnet-mask definition)\
**Difficulty:** Intermediate

A Linux machine has this network configuration:

``` text
IP:      192.168.10.25/24
Gateway: 192.168.10.1
```

It wants to send a packet to `192.168.11.20`.

Assuming the routing table contains the default route through the stated
gateway, what will the machine normally do?

A. Send an ARP request directly for `192.168.11.20`.\
B. Send the packet to its default gateway after resolving the gateway's
MAC address.\
C. Broadcast the packet to all devices in its subnet.\
D. Drop the packet because the destination IP is private.

**Correct answer: B**

**Technical competency tested:** - CIDR notation - `/24` subnet
calculation - Same-subnet versus different-subnet communication -
Default gateway - Routing decisions

**Why replace:** The original asks for a definition. This version checks
whether the candidate can apply subnetting knowledge to determine the
next hop.

## Proposed Q14 --- KVM: TAP/vnet Networking

**Status:** Replace existing Q14 (`/dev/kvm`)\
**Difficulty:** Intermediate

In a typical KVM/QEMU setup, a VM's virtual network interface is
connected to a Linux bridge using a TAP interface, commonly appearing as
`vnet0`.

What is the primary role of this interface?

A. It connects the VM's virtual NIC to the host's networking
infrastructure.\
B. It allocates memory to the VM.\
C. It translates guest CPU instructions into host CPU instructions.\
D. It assigns the VM's IP address through DHCP automatically.

**Correct answer: A**

**Technical competency tested:** - TAP interfaces - Virtual NICs - Host
networking - Linux bridge connectivity

**Why replace:** Knowing the `/dev/kvm` path is useful foundational
knowledge, but the proposed question tests how virtual networking is
connected in a real KVM environment. A TAP interface does not itself
assign an IP address.

## Proposed Q15 --- KVM: CPU Overcommitment and Contention

**Status:** Replace existing Q15 (broad CPU contention investigation)\
**Difficulty:** Intermediate--Advanced

A physical Linux host has 8 logical CPUs. It is running several VMs,
each configured with 4 vCPUs.

When all VMs run CPU-intensive workloads simultaneously, their
performance decreases significantly.

What is the most likely explanation?

A. Each VM's 4 vCPUs are guaranteed dedicated physical cores.\
B. The hypervisor schedules competing vCPU workloads on the available
physical CPU resources, potentially causing contention.\
C. The VMs automatically switch from KVM to QEMU emulation.\
D. The host's RAM automatically converts into CPU cores.

**Correct answer: B**

**Technical competency tested:** - vCPU versus physical CPU - CPU
overcommitment - Hypervisor scheduling - Resource contention - VM
performance

**Why replace:** The original asks candidates to name an investigation
area without providing enough evidence. This version tests their
understanding of virtual CPU allocation and host resource contention.
