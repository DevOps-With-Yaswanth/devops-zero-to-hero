# 🚀 Day 3 — Virtual Machines & Servers

---

# 📌 Agenda

- What is a Server?
- Types of Servers
- Physical Server
- Problems with Physical Servers
- What is Virtualization?
- What is a Virtual Machine (VM)?
- Physical vs Virtual Machines
- What is a Hypervisor?
- Types of Hypervisors
- Benefits of Virtualization
- Real-Time Example

---

# 🌍 What is a Server?

A server is a computer that provides services, resources, or data to other computers.

Servers are used to:
- host applications
- store data
- run websites
- manage databases
- handle user requests

---

# 💡 Simple Example

When you open:

```text
www.amazon.com
```

your request goes to Amazon servers.

Those servers:
- process requests
- fetch data
- return web pages

---

# 🖥️ Types of Servers

Common server types:

| Server Type | Purpose |
|---|---|
| Web Server | Hosts websites |
| Database Server | Stores application data |
| Application Server | Runs business logic |
| File Server | Stores files |
| Mail Server | Handles emails |

---

# 🏢 What is a Physical Server?

A physical server is a real hardware machine.

It contains:
- CPU
- RAM
- Storage
- Network card
- Operating System

---

# 🔻 Physical Server Architecture

```mermaid
flowchart TD

A[Physical Hardware]
A --> B[Operating System]
B --> C[Application]
```

---

# 📖 Example of Physical Server

Suppose a company purchases:

- 64 GB RAM
- 16 CPU cores
- 2 TB Storage

and installs:
- Linux
- Database
- Web application

directly on hardware.

This is a physical server setup.

---

# ❌ Problems with Physical Servers

---

# 1️⃣ Resource Wastage

Most applications do not use full hardware capacity.

Example:
- 64 GB RAM available
- application uses only 8 GB

Remaining resources are wasted.

---

# 2️⃣ High Cost

Companies needed:
- separate hardware
- cooling systems
- maintenance
- data center space

This increased infrastructure cost.

---

# 3️⃣ Difficult Scaling

If traffic increases:
- new hardware must be purchased
- installation takes time

Scaling becomes slow.

---

# 4️⃣ Hardware Dependency

If hardware fails:
- application goes down
- downtime increases

---

# 🌍 What is Virtualization?

Virtualization is the process of creating virtual versions of physical resources.

Using virtualization,
one physical machine can run multiple virtual machines.

---

# 🎯 Goal of Virtualization

✅ Better resource utilization  
✅ Reduced cost  
✅ Faster provisioning  
✅ Improved scalability  
✅ Better isolation

---

# 🔄 Virtualization Architecture

```mermaid
flowchart TD

A[Physical Hardware]
A --> B[Hypervisor]

B --> C[VM 1]
B --> D[VM 2]
B --> E[VM 3]

C --> F[Linux OS]
D --> G[Windows OS]
E --> H[Ubuntu OS]
```

---

# 💻 What is a Virtual Machine (VM)?

A Virtual Machine is a software-based computer that runs like a real computer.

Each VM has:
- its own OS
- CPU allocation
- memory allocation
- storage
- network

---

# 📖 Example of VM

One physical server can run:

| VM | Operating System |
|---|---|
| VM 1 | Ubuntu |
| VM 2 | Windows Server |
| VM 3 | CentOS |

All inside one physical machine.

---

# 🎯 Benefits of Virtual Machines

✅ Multiple OS on single hardware  
✅ Better hardware utilization  
✅ Isolation between applications  
✅ Faster provisioning  
✅ Easier backup & recovery  
✅ Reduced infrastructure cost

---

# ⚖️ Physical vs Virtual Machines

| Physical Server | Virtual Machine |
|---|---|
| Single OS | Multiple OS |
| Hardware dependent | Software-based |
| Higher cost | Lower cost |
| Slow provisioning | Fast provisioning |
| Low scalability | High scalability |
| Poor resource utilization | Better resource utilization |

---

# 🌍 What is a Hypervisor?

A Hypervisor is software that creates and manages Virtual Machines.

It acts as a layer between:
- hardware
- virtual machines

---

# 🔄 Hypervisor Working Diagram

```mermaid
flowchart TD

A[Physical Server]
A --> B[Hypervisor]

B --> C[VM 1]
B --> D[VM 2]
B --> E[VM 3]
```

---

# 🎯 Responsibilities of Hypervisor

Hypervisor manages:
- CPU allocation
- Memory allocation
- Storage allocation
- Network virtualization
- VM isolation

---

# 🧩 Types of Hypervisors

---

# 1️⃣ Type 1 Hypervisor (Bare Metal)

Installed directly on hardware.

Examples:
- VMware ESXi
- Hyper-V
- Xen

---

# 🔻 Type 1 Hypervisor Diagram

```mermaid
flowchart TD

A[Physical Hardware]
A --> B[Hypervisor]
B --> C[VM 1]
B --> D[VM 2]
```

---

# 🎯 Advantages of Type 1

✅ Better performance  
✅ High security  
✅ Enterprise usage  
✅ Direct hardware access

---

# 2️⃣ Type 2 Hypervisor

Installed on top of operating system.

Examples:
- VirtualBox
- VMware Workstation

---

# 🔻 Type 2 Hypervisor Diagram

```mermaid
flowchart TD

A[Physical Hardware]
A --> B[Host Operating System]
B --> C[Hypervisor]
C --> D[VM 1]
C --> E[VM 2]
```

---

# 🎯 Advantages of Type 2

✅ Easy setup  
✅ Good for learning  
✅ Ideal for personal laptops

---

# 📌 Real-Time Example

Suppose a company has:

```text
1 Physical Server
128 GB RAM
32 CPU Cores
```

Using virtualization,
they can create:

| VM | Purpose |
|---|---|
| VM 1 | Jenkins Server |
| VM 2 | Kubernetes Master |
| VM 3 | Monitoring Server |
| VM 4 | Database Server |

Instead of buying separate hardware.

---

# ☁️ How Cloud Uses Virtualization

Cloud providers like:
- AWS
- Azure
- GCP

heavily use virtualization.

When you launch:
```text
AWS EC2 Instance
```

you are actually creating a Virtual Machine.

---

# 🔥 Why DevOps Engineers Must Learn Virtualization?

DevOps engineers work with:
- cloud servers
- Linux VMs
- Kubernetes nodes
- CI/CD servers

Understanding virtualization is very important.

---

# 🧠 Summary

Today we learned:

✅ What is a server  
✅ Physical servers  
✅ Problems with physical infrastructure  
✅ Virtualization concepts  
✅ Virtual Machines  
✅ Hypervisors  
✅ Type 1 & Type 2 Hypervisors  
✅ Physical vs Virtual Machines

---


