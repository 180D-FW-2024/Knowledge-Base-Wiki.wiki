<div style="text-align: center;">
    <img src="https://github.com/user-attachments/assets/e970549c-98f0-4610-a0a9-224340274436" alt="containerization vs virtualization">
</div>

# Overview

Improvements in traditional computing architecture have made single physical machines extremely powerful. However, most applications rarely utlize the entire stack of hardware resources. In recent years, virtualization and containerization have become key technologies in revolutionizing modern computing environments. Both technologies have become the backbone of large cloud data centers, improving resource utilization and the organization’s return-on-investment. This article provides a detailed overview of virtualization and containerization, comparing their architecture, use cases, and benefits.

# What is Virtualization?

Virtualization is a technology that enables the creation of multiple simulated environments or "virtual machines" (VMs) on a single physical machine. These virtual machines operate as independent systems, with their own operating systems, applications, and resources. Virtualization abstracts the hardware, allowing multiple VMs to share the same underlying physical hardware without interfering with each other. When discussing VMs, its important to define what the hypervisor is. A hypervisor, or virtual machine monitor (VMM), is software that creates and manages VMs by separating the operating system and applications from the physical hardware. They can be either ran on the host’s hardware or on top of an existing operating system.

<div style="text-align: center;">
    <img src="https://github.com/user-attachments/assets/99d674a5-b601-4b58-b2c8-9dbfff5eb970" alt="virtualization">
</div>

### Full Virtualization and Para Virtualization
Furthermore, Virtualization can be divided into two types: full and para virtualization. As the name suggest, full virtualization creates virtual versions of the processor, memory, storage device, and network resource to run on their own dedicated guest OS such that the virtualized environments are unaware they are being virtualized. The goal here is to run binaries from the OSs as userlevel processes on top of the hypervisor. On the other hand, para virtualization essentially lets the guest OS see the real hardware underneath the hypervisor and by relation, access and utilize the real hardware resources. If you would like to dive into the technical details on how this is done, look into how Xen employs tricks like page coloring and exploiting the characteristics of the underlying hardware to achieve this type of virtualization. [4]

# What is Containerization?
Containerization, often associated with technologies like Docker, is a lightweight form of virtualization. Containers virtualize the operating system rather than the hardware, sharing the host OS’s kernel and, in many cases, other components. It promises same level of isolation and security as a virtual machine and is more tightly integrated with the host operating system. Container contains only the application and its dependencies, making it a lightweight and highly portable environment.
The key components associated with containerization is a container engine to create and deploy containers, the containers itself that run on the host OS, and possibly an orchestration tool to help manage and scale containerized applications across multiple hosts.

![container](https://github.com/user-attachments/assets/023299b1-8656-405e-8c46-39808e4aef63)

LXC, Docker, and rkt are the leading container technologies each with their own specialties. To summarize, LXC allows multiple running applications on a single OS, Docker does not and instead builds a single application environment. Rkt was built on top of Docker to fix security issues pertaining to root-level access using image signature verification. [3]

# Comparing Virtualization and Containerization
<div align="center">

| Feature                | Virtualization                          | Containerization                      |
|-----------------------|-----------------------------------------|--------------------------------------|
| **Technology**        | Hypervisor (e.g., VMware, Hyper-V)      | Container Engine (e.g., Docker)      |
| **Isolation Level**   | Hardware-level isolation (VMs)          | OS-level isolation (Containers)      |
| **Boot Time**         | Minutes (OS boot required)              | Seconds (Shares host OS kernel)      |
| **Resource Usage**    | High (includes full OS per VM)          | Low (lightweight and efficient)      |
| **OS Compatibility**  | Runs different OS types per VM          | Typically uses the host OS kernel    |
| **Portability**       | Less portable due to OS dependencies    | Highly portable across environments  |
| **Security**          | Strong isolation (dedicated OS)         | Weaker isolation (shared kernel)     |
| **Performance**       | Lower due to hypervisor overhead        | Near-native performance              |
| **Use Case**          | Legacy applications, full OS needs      | Microservices, cloud-native apps     |
| **Management Tools**  | VMware vSphere, Microsoft SCVMM         | Docker, Kubernetes                   |
| **Resource Overhead** | Higher (CPU, RAM)                      | Lower (shares binaries/libraries)    |
| **Scalability**       | Moderate scalability                   | High scalability and flexibility     |

</div>

# Performance in Cloud Architecture
This article will discuss virtualization and containerization in the context of cloud computation as these tend to be the leading industrial application. To do this, we first need to define the 3 critical cloud architectures: Infrastructure as a service (IaaS), Platform as a Service (PaaS), and Software as a Service (SaaS). Infrastructure as a Service is a cloud computing service that provides on-demand access to computing resources such as servers, storage, or networking solutions. Platform as a Service provides a complete environment for developing, running, and managing applications. Developers can build an entire software “platform” on the cloud with common providers such as AWS, GCP, or Azure. Finally, Software as a Service allows users to access and use software applications seamlessly over the internet, where the entire software usually runs natively within a browser. [1]

![iaaspaassaas](https://github.com/user-attachments/assets/20887b49-f0d2-4f63-a5f1-b4d93c3bac77)

### Infrastructure as a service (IaaS)
IaaS tend to prefer robustness over portability. It should not be a surprise that the better alternative for IaaS is virtualization. Since containers lack OS flexibility, it is difficult to provide a variety of infrastructure to developers if physical machines are broken up into containers. Furthermore, containers, unlike VMs, share a host OS, making them inherently weaker than VMs in terms of security. [3]

### Software as a Service (SaaS)
With SaaS, containers tend to be more capable of handling multiple request per second compared to its virtualized counterparts. This lends itself to the fact that SaaS runs as a complete package without the need for changes in the semantics. The product therefore can reach a wider audience and its performance in dealing with this influx of users would determine the quality of the product. [1]

### Platform as a Service (PaaS)
With PaaS it not quite as simple. Since it exhibits half of each quality from both side of the architecture extremes, PaaS can be built either with a VM or container with equal success. There are three proven ways to implement PaaS:

<ol>
  <li>An application runs in an application level container directly on the host OS (containers) </li>
  <li>An application runs in a VM, with each application on its own VM (virtual machines)</li>
  <li>Each application runs in a containers which is ran on a VM that is meant to host applications</li>
</ol>

A middle-of-the-road  architecture requires a middle-of-the-road approach to best optimize performance. That is why option 3 is the most common implementation choice for PaaS vendors. This extra layer of complexity allows applications to be isolated but also utilize and distribute a fair share of CPU time to all applications running on the VM. [2]

# Practical Tutorial: Setting Up a Virtual Machine and a Docker Container
## Virtualization
### Step 1 : Install VirtualBox
* Download and install VirtualBox from the official website (https://www.virtualbox.org/).
### Step 2 : Install a Guest OS ISO File
* Download an installation media. Example: Ubuntu (https://ubuntu.com/download/desktop)
### Step 3 : Create a New VM
1. Open VirtualBox and click New.
2. Enter the name and choose the operating system you installed.
3. Set the memory and disk space allocation based on requirements.

## Containerization
### Step 1 : Install Docker
* On Linux: Install Docker via the package manager (e.g., sudo apt install docker on Ubuntu).
* On Windows/Mac: Download Docker Desktop from https://www.docker.com/ and install it.
### Step 2 : Running the Container
1. Open the terminal and use the following command to pull a simple web server container
```docker run -d -p 8080:80 nginx```
2. Access the web server by navigating to http://localhost:8080 in your browser.

# Conclusion
Both virtualization and containerization have revolutionized computing, offering unique advantages depending on application needs. Virtualization provides robust isolation and compatibility, while containerization excels in efficiency, portability, and speed. Understanding the differences in the context of cloud architectures helps organizations optimize resources. Whether deploying VMs or containers, each technology is a key enabler in today’s cloud and data center environments.

# Reference
<ol>
  <li>A. M, A. Dinkar, S. C. Mouli, S. B and A. A. Deshpande, "Comparison of Containerization and Virtualization in Cloud Architectures," 2021 IEEE International Conference on Electronics, Computing and Communication Technologies (CONECCT), Bangalore, India, 2021, pp. 1-5, doi: 10.1109/CONECCT52877.2021.9622668. keywords: {Cloud computing;Conferences;Architecture;Computer architecture;Containers;Market research;Robustness;cloud architectures;SaaS;PaaS;IaaS;Virtualization},</li>
  <li>R. Dua, A. R. Raja and D. Kakadia, "Virtualization vs Containerization to Support PaaS," 2014 IEEE International Conference on Cloud Engineering, Boston, MA, USA, 2014, pp. 610-614, doi: 10.1109/IC2E.2014.41. keywords: {Containers;Linux;Kernel;Virtual machining;Security;Resource management;File systems;container;virtualization;paas},</li>
  <li>Bhardwaj, A., Krishna, C.R. Virtualization in Cloud Computing: Moving from Hypervisor to Containerization—A Survey. Arab J Sci Eng 46, 8585–8601 (2021). https://doi.org/10.1007/s13369-021-05553-3</li>
  <li>J. Watada, A. Roy, R. Kadikar, H. Pham and B. Xu, "Emerging Trends, Techniques and Open Issues of Containerization: A Review," in IEEE Access, vol. 7, pp. 152443-152472, 2019, doi: 10.1109/ACCESS.2019.2945930. keywords: {Containers;Virtualization;Security;Cloud computing;Virtual machine monitors;Linux;Tools;Virtualization;containerization;management and orchestration;isolation and security},</li>
</ol>