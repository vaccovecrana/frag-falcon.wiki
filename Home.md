# Overview

Frag-falcon is a Firecracker micro VM management tool, which allows you to create Firecracker VMs from Docker images.

## Rationale Behind Choosing MicroVMs

When deploying a Docker or Podman container, the root file system within the container leverages the host's kernel to operate. This creates a "hybrid" environment where both the container and the host share the same Linux kernel version. While efficient, host and guest are still somewhat coupled in terms of resource isolation.

Firecracker MicroVMs on the other hand allow for better isolation from the host's resources, similar to what QEMU provides, but tailored for  lightweight and fast-booting operation.

## Motivation for Development

Like many others these days, I relied heavily on Podman for creating and managing containers, along with tools like Portainer for orchestration. However, I encountered issues with Podman’s preferred network backend, Netavark, particularly in maintaining [stable DHCP assignments](https://github.com/containers/netavark/issues/811) for containers accessible from my internal network.

This led me to consider whether it was possible to move away from container runtimes altogether. Instead of relying on a second layer of container and networking setups, I explored the idea of migrating my Docker images and associated storage volumes to VMs. Firecracker, with its minimalist, single-binary container runtime, seemed like a natural fit for this experiment. Coupling that with well-known Linux networking components like bridges and tap devices allowed me to reduce the number of moving pieces.

So `flc` was initially a one-month experiment aimed at determining whether I could transition from container-based virtualization to a MicroVM-based approach. While it may not be suitable for everyone, it has proven effective in my scenario, and it may serve as a valuable tool for others facing similar challenges in their virtualization workflows.