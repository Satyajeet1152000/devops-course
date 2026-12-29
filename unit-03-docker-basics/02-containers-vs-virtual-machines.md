# 2. Containers vs Virtual Machines

A **container** is a running app packed together with everything it needs: code, libraries and tools. It runs the same way on a laptop, a test server and in the cloud.

This removes the old problem of *"it works on my machine"*.

## What is the difference?

```text
     Virtual machines                  Containers

┌───────┐  ┌───────┐            ┌───────┐  ┌───────┐
│ App A │  │ App B │            │ App A │  │ App B │
│ Libs  │  │ Libs  │            │ Libs  │  │ Libs  │
│ Linux │  │ Linux │            └───────┘  └───────┘
└───────┘  └───────┘            ┌──────────────────┐
┌──────────────────┐            │      Docker      │
│    Hypervisor    │            ├──────────────────┤
├──────────────────┤            │ One Linux kernel │
│     Hardware     │            ├──────────────────┤
└──────────────────┘            │     Hardware     │
                                └──────────────────┘
```

A virtual machine (VM) includes a whole operating system. Containers share the **kernel**, the core of the system, so they are much smaller.

| | Virtual machine | Container |
| --- | --- | --- |
| Contains | Full operating system and app | App and its libraries |
| Typical size | Gigabytes | Megabytes |
| Start time | Many seconds to minutes | Often under a second |
| Separation | Stronger | Weaker, because the kernel is shared |
| Good for | Different operating systems, strong separation | Packing and running apps |

They are often used together. In the cloud, containers usually run inside virtual machines, such as AWS EC2 servers.

## Install Docker

**Windows and Mac:** install [Docker Desktop](https://docs.docker.com/desktop/) and start it. On Windows, turn on the connection to Ubuntu under *Settings → Resources → WSL integration*.

**Ubuntu**, including a Multipass VM:

```bash
sudo apt update
sudo apt install -y docker.io docker-buildx docker-compose-v2
sudo usermod -aG docker "$USER"
```

Log out and in again, so that the group change takes effect.

> **⚠️ The `docker` group gives as much power as root.** On a shared server, add only trusted users.

Check the installation:

```bash
docker version
docker run --rm hello-world
```

`docker version` should show both a **Client** and a **Server** part. The second command prints `Hello from Docker!`.

What happened:

```text
docker run hello-world
   │
   ├─ 1. Is the image on this machine?   No
   ├─ 2. Download it from Docker Hub
   ├─ 3. Create a container from the image
   └─ 4. Run it, show the output, stop
```

## See how a container works

**It has its own files.** The container runs Alpine, a very small Linux, whatever the main system is:

```bash
docker run --rm alpine:3.23 cat /etc/os-release
```

```text
NAME="Alpine Linux"
...
```

**It sees only its own processes:**

```bash
docker run --rm alpine:3.23 ps
```

```text
PID   USER     TIME  COMMAND
    1 root      0:00 ps
```

The app thinks it is alone, and it has PID 1.

**It shares the kernel.** On Ubuntu, both commands print the same version:

```bash
uname -r
docker run --rm alpine:3.23 uname -r
```

On Mac and Windows, the second command shows a Linux version. Containers need a Linux kernel, so Docker Desktop runs a small hidden Linux VM for them.

**It starts quickly:**

```bash
time docker run --rm alpine:3.23 echo "started"
```

The time includes creating the container, running it and removing it. Run it twice, because the first run may include the download.

## How the separation works

A container is not a small VM. It is a normal Linux process with limits around it:

| Linux feature | What it limits |
| --- | --- |
| **Namespaces** | What the process can **see**: files, processes, network |
| **Cgroups** | What the process can **use**: memory and CPU |

Set a limit of 100 MB of memory and half a CPU:

```bash
docker run -d --rm --name limited --memory 100m --cpus 0.5 alpine:3.23 sleep 300
docker stats --no-stream limited
docker stop limited
```

The `MEM USAGE / LIMIT` column shows `100MiB` as the limit.

`docker stop` takes about ten seconds here. The reason is explained in [Logs and debugging](05-ports-volumes-and-logs.md#part-3-logs-and-debugging).

## The parts of Docker

| Part | Job |
| --- | --- |
| **Docker client** | The `docker` command |
| **Docker daemon** | The background service that does the work |
| **Image** | The package: files plus instructions to start |
| **Container** | A running copy of an image |
| **Registry** | A store for images, such as Docker Hub or Amazon ECR |

## Common errors

| Error | Reason | Fix |
| --- | --- | --- |
| `Cannot connect to the Docker daemon` | Docker is not running | Start Docker Desktop, or `sudo systemctl start docker` |
| `permission denied ... docker.sock` | The user is not in the `docker` group | `sudo usermod -aG docker "$USER"`, then log in again |
| `command not found: docker` in WSL | WSL integration is off | Turn it on in Docker Desktop |
| `toomanyrequests` | Docker Hub's download limit was reached | Wait, or run `docker login` with a free account |

## Practice

1. Print the Linux version of the `ubuntu:26.04` image without installing Ubuntu.
2. Run `docker run --rm alpine:3.23 ls /home`. Why does it not show the files of the main machine?
3. A company must run a Windows program and a Linux program on one Linux server. Is a container enough for both?

<details>
<summary>Answers</summary>

1. `docker run --rm ubuntu:26.04 cat /etc/os-release`
2. The container has its own file system. Files from the main machine appear only when they are shared on purpose, as shown in [Volumes](05-ports-volumes-and-logs.md#part-2-volumes).
3. No. Containers share the Linux kernel, so the Windows program needs a virtual machine.

</details>

## Summary

- A container packs an app with everything it needs.
- VMs contain a whole operating system; containers share the kernel.
- A container is a normal process with limits on what it can see and use.

**Next:** [Images and Containers](03-images-and-containers.md)
