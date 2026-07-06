---
title: "Container Networking Demystified: Bridges, Overlays, and CNI"
date: "2026-07-06"
description: "Understanding how containers talk to each other, from Linux bridges to Kubernetes CNI plugins."
tags: ["docker", "networking", "kubernetes"]
---
# Container Networking Demystified: Bridges, Overlays, and CNI

Let’s be honest: container networking can feel like black magic. You spin up a few containers, and they just sort of... talk to each other. But how? What’s actually happening under the hood? And when you move from Docker to Kubernetes, why does the complexity seem to multiply?

Today, we’re breaking it all down—from Linux bridges to Kubernetes CNI plugins. Whether you’re troubleshooting connectivity issues or just trying to wrap your head around the basics, I’ll walk you through the key concepts with real-world examples.

---

## How Containers Talk: The Basics

When you run a container, it’s essentially a lightweight process wrapped in a layer of isolation (namespaces, cgroups, etc.). But by default, containers don’t exist in some magical void—they rely on the host’s networking stack to communicate.

Here’s the simplest example: when you run a container with Docker, it typically connects to a virtual Ethernet bridge on your host. Think of this bridge as a virtual switch that connects containers to the outside world.

Try this:

```bash
# Run a container with Docker
docker run -it --rm ubuntu bash

# In another terminal, inspect the Docker bridge
sudo ip addr show docker0
```

The `docker0` bridge is where most Docker containers connect by default. If your container pings another container or an external IP, it’s routed through this bridge.

---

## Linux Bridges: The Foundation

Let’s dig deeper into that `docker0` bridge. In Linux, a network bridge acts like a virtual switch—it connects multiple network interfaces so they can talk to each other.

Here’s a simple way to create your own Linux bridge:

```bash
# Create a Linux bridge
sudo ip link add name my-bridge type bridge

# Bring the bridge up
sudo ip link set dev my-bridge up

# Attach a network interface (e.g., eth0) to the bridge
sudo ip link set dev eth0 master my-bridge
```

This is essentially what Docker does behind the scenes with `docker0`. When you launch a container, Docker creates a virtual Ethernet interface (called a veth pair) and attaches one end to this bridge.

The bridge handles the routing between your containers and the host. If you’ve ever had trouble with containers not reaching the outside world, there’s a good chance something’s wrong with this bridge configuration.

---

## Overlay Networks: Scaling Across Hosts

Bridges are fine for single-host setups, but what about multi-host environments? This is where overlay networks come in. Overlay networks create a virtual network that spans multiple physical hosts, allowing containers on different machines to communicate as if they were on the same LAN.

Docker’s built-in support for overlay networks is a great starting point. Here’s how to set it up:

```bash
# Initialize a Docker Swarm
docker swarm init

# Create an overlay network
docker network create --driver overlay my-overlay

# Run containers that use the overlay network
docker run -d --network my-overlay --name container1 nginx
docker run -d --network my-overlay --name container2 nginx
```

With this setup, `container1` and `container2` can talk to each other—even if they’re running on separate hosts in your Swarm cluster.

Under the hood, Docker uses VXLAN (a tunneling protocol) to create this overlay. The network traffic between containers is encapsulated in UDP packets, which are sent across the physical network.

---

## Kubernetes Networking: Enter CNI Plugins

Kubernetes networking takes things to another level. Instead of relying on a default bridge like Docker does, Kubernetes delegates networking to plugins that follow the Container Network Interface (CNI) specification.

That’s a fancy way of saying: Kubernetes doesn’t care how the networking happens, as long as it works. This flexibility means you can swap out different CNI plugins depending on your needs—like Calico for policy enforcement or Flannel for simplicity.

Here’s a quick example using `kind` (Kubernetes in Docker) with the Calico CNI plugin:

```yaml
# kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
networking:
  disableDefaultCNI: true
nodes:
  - role: control-plane
  - role: worker
```

After creating this cluster (`kind create cluster --config=kind-config.yaml`), you can install Calico like this:

```bash
# Apply the Calico manifest
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
```

Calico installs as a set of pods and handles networking across your Kubernetes cluster. It uses BGP (Border Gateway Protocol) for routing, and it supports advanced features like network policies.

Want to verify that networking is working? Try deploying two pods and running a ping between them:

```yaml
# pod-a.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-a
spec:
  containers:
  - name: busybox
    image: busybox
    command: ["sh", "-c", "sleep 3600"]

# pod-b.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-b
spec:
  containers:
  - name: busybox
    image: busybox
    command: ["sh", "-c", "sleep 3600"]
```

```bash
# Apply both pods
kubectl apply -f pod-a.yaml
kubectl apply -f pod-b.yaml

# Run a ping test from pod-a to pod-b
kubectl exec pod-a -- ping pod-b
```

If the ping succeeds, your CNI plugin is doing its job.

---

## Gotchas: When Networking Breaks

Here are some common issues to watch for when working with container networking:

1. **IP Overlap**: If the IP ranges for your container network conflict with your host network, you’ll run into routing problems. Choose non-overlapping subnets when configuring your networks.
   
2. **Firewall Rules**: Some CNI plugins, like Calico, rely on specific ports for communication. If your host’s firewall blocks these ports, your containers won’t be able to talk to each other.

3. **MTU Mismatches**: VXLAN-based overlay networks like Flannel often lower the MTU (Maximum Transmission Unit) to account for encapsulation overhead. If your physical network can’t handle this, packets might get dropped.

4. **DNS Issues**: Kubernetes uses a cluster DNS service (like CoreDNS) for resolving names between pods. If DNS isn’t set up properly, you’ll see weird connectivity issues—especially in multi-host setups.

---

## Actionable Takeaways

1. **Start Small**: Learn the basics of Linux bridges and Docker’s networking stack before diving into Kubernetes.
   
2. **Experiment with CNI Plugins**: Don’t settle for the default. Try out different plugins (Calico, Flannel, WeaveNet) to see which fits your use case.

3. **Troubleshoot Methodically**: When something breaks, check the basics first—bridges, IP ranges, firewall rules—before blaming your container runtime or CNI.

4. **Understand the Tradeoffs**: Simplicity (like Docker’s default bridge) often comes at the cost of scalability. Know when to upgrade to overlay networks or Kubernetes.

Container networking doesn’t have to be a mystery. With a bit of exploration and hands-on practice, it’ll start to make sense—and you’ll be better equipped to troubleshoot when things go awry.

Have questions or war stories about container networking? Share them in the comments—I’d love to hear from you!
