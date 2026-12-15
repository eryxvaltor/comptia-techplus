## What Is Cloud Computing

Cloud computing is any case where computing services are delivered to a customer at a remote location over a network. The technology behind it is invisible to the customer.

| Example | What Is Happening |
|---|---|  
| Gmail | Google provides email service over the internet; you just open a browser |
| Building a server in AWS or Azure | Appears to be your own server, but it is a virtualized server in a massive data center on hardware shared with many other customers |
| Script that follows up with customers in Salesforce | Your code runs on top of Salesforce's cloud-based platform; Salesforce manages how it executes |

### NIST Definition

The National Institute of Standards and Technology (NIST) defines cloud computing as a model for enabling ubiquitous, convenient, on-demand network access to a shared pool of configurable computing resources that can be rapidly provisioned and released with minimal management effort or service provider interaction.

| Part of the Definition | Meaning |
|---|---|
| Ubiquitous and convenient | Resources are everywhere; with internet access you can reach them |
| On demand | Create and destroy resources as needed; a new server runs in seconds with a few clicks |
| Network access | Usually over the internet; private clouds may be available only on private networks |
| Shared pool of resources | Configured for different purposes by different users; allows oversubscription (not everyone uses all resources at the same time); gives economies of scale |
| Any computing service | Networking, servers, storage, applications, other services |
| Rapidly provisioned | Self-service, no need to ask the vendor for a new server; seemingly infinite capacity |

---

## Virtualization

Virtualization is the driving force behind cloud computing infrastructure.

### History

- Early enterprise computing: confined to the data center and its mainframe, tended by dozens of professionals
- 1980s and 1990s: moved to client-server computing
- Client-server benefits: computing power on the desktop, dedicated servers for specific functions, data centers with discrete servers easier to maintain than a mainframe
- Problem: many servers sat idle waiting for bursts of activity, wasting resources
- Virtualization: many virtual servers share the same underlying hardware, so memory, storage, and processing power shift to where they are needed
- Platforms: VMware, Microsoft Hyper-V

### How It Works

| Component | Role |
|---|---|
| Host machine | Has the physical hardware |
| Guest machines | Virtual machines that run their own operating systems on the host's hardware |
| Hypervisor | Special software on the host that manages the guests; tricks each guest into thinking it runs on its own hardware |

The guest operating system has no idea it is virtualized, so software on it works the same as on a physical server.

### Hypervisor Types

| Type | Details |
|---|---|
| Type 1 (bare metal) | Runs directly on top of the hardware and hosts guest operating systems on top; most common form in data centers |
| Type 2 | The physical machine runs its own operating system and the hypervisor runs as a program on top; common on personal computers; examples: VirtualBox, Parallels |

### Security Concerns

- VM isolation: on a physical server each machine has its own dedicated processor and memory, so compromising one doesn't give access to others; in a virtualized environment an attacker who breaks out of the guest operating system might reach other systems
- VM escape attack: breaking out of the virtualized guest operating system
- Virtualization is designed to enforce isolation strictly and providers take these vulnerabilities seriously
- Pay attention to security updates for virtualization platforms and patch promptly
- VM sprawl: virtualization makes new servers easy to create (a few clicks), leading to large numbers of unused and abandoned servers on the network
- VM sprawl is wasteful and a security risk, since those servers aren't maintained and may accumulate vulnerabilities if unpatched

---

## Cloud Service Models

Cloud services are described as XaaS, anything as a service, where X is the type of service delivered. The cloud reference architecture defines three categories.

### Software as a Service (SaaS)

The provider delivers an entire application. Customers don't worry about processing, storage, networking, or other infrastructure. The vendor writes the application and configures the servers. Often accessed through a web browser, so little configuration is needed.

- Email: Google Apps, Microsoft Office 365
- Storage, collaboration, and sync across devices: Box, Dropbox
- Specialized: credit card processing, travel and expense reporting management

### Infrastructure as a Service (IaaS)

Customers buy basic computing resources from vendors and piece them together into customized IT solutions. Resources include compute capacity, data storage, and other basic building blocks.

- Major vendors: Amazon Web Services, Microsoft Azure, Google Compute Engine

### Platform as a Service (PaaS)

Vendors provide a platform where customers run their own application code without worrying about server configuration. A middle ground between infrastructure and software as a service.

Example, AWS Lambda:

- Click Lambda in the AWS dashboard
- Create a Lambda function
- Pick a blueprint (example: Lambda canary)
- Skip scheduling and take default values
- Name the function (example: my canary), choose a language (example: Python), edit the example code
- Save to the AWS servers; it runs in response to events or on a configured schedule

This is also called function as a service (FaaS) or serverless computing, since the user doesn't need to know anything about the underlying servers.

### Shared Responsibility Model

Vendors and customers each take responsibility for different parts of security.

| Model | Vendor Responsible For | Customer Responsible For |
|---|---|---|
| IaaS | Security of their hardware and data center | Operating system, applications, and data |
| PaaS | Operating system (responsibility shifts to the vendor) and below | Data and applications |
| SaaS | Almost everything | Knowing what data is stored in the service and applying appropriate access controls |

Understanding the shared responsibility model is critical for security professionals in a public cloud environment.

---

## Cloud Deployment Models

| Model | Details |
|---|---|
| Private cloud | Organization wants the flexibility, scalability, agility, and cost effectiveness of the cloud without sharing computing resources; builds and runs its own cloud infrastructure or pays another organization to do it |
| Public cloud | Multi-tenancy model; providers build massive infrastructure in their data centers and make the resources available to all comers; the same physical hardware may run workloads for many customers at the same time |
| Hybrid cloud | Combination of public and private; public cloud for some workloads, own private cloud for others, often because of data sensitivity concerns |

Exam: no one cloud model is inherently superior.

- Public cloud heavy approach: greater cost savings
- Regulatory requirements: some organizations are prohibited from shared tenancy computing
