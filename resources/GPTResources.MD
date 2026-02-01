# Linux Systems Mastery Guide

This repository is a structured, hands-on guide to mastering Linux internals.
It focuses on understanding *how Linux actually works*, not just how to use commands.

The guide is organized by core system domains. Each section includes:
- Core concepts
- High-quality online learning resources
- Practical, quick experiments you can run in a Linux environment

The companion Docker setup provides a safe sandbox for experimentation.

---

## How to Use This Repository

1. Clone the repo
2. Start a Linux lab environment:
   ```bash
   docker run -it --privileged --cap-add=SYS_ADMIN ubuntu:22.04 bash
Install tools as needed:

apt update && apt install -y procps iproute2 iputils-ping strace tcpdump util-linux
Work through sections in order, running the experiments as you go

1. Process Model and Scheduling
Core Concepts
Process lifecycle (fork, exec, exit)

Parent/child relationships

Process states (running, sleeping, zombie, uninterruptible)

Signals and signal handling

Linux scheduler (CFS)

Priority and niceness

Learning Resources
Linux Kernel Documentation: Processes
https://docs.kernel.org/scheduler/

Kernel Newbies: Process Scheduling
https://kernelnewbies.org/Kernel/ProcessScheduler

Brendan Gregg: Linux Performance – Process Analysis
https://www.brendangregg.com/linuxperf.html

Practical Experiments
ps aux --forest
top
htop
sleep 300 &
kill -TERM <pid>
kill -KILL <pid>
strace -f ls
Observe zombie processes:

bash -c 'sleep 1 & exit'
ps aux | grep Z
2. Memory Management
Core Concepts
Virtual memory

Resident Set Size (RSS) vs Virtual Memory (VIRT)

Page cache

Swapping

Out-of-Memory (OOM) killer

Memory overcommit

Copy-on-write

Learning Resources
Linux Kernel Documentation: Memory Management
https://docs.kernel.org/mm/

Red Hat: Understanding Linux Memory Usage
https://www.redhat.com/sysadmin/memory-overcommit

Brendan Gregg: Linux Memory Analysis
https://www.brendangregg.com/linuxperf.html#Memory

Practical Experiments
free -h
vmstat 1
cat /proc/meminfo
Create memory pressure:

python3 -c 'a=[bytearray(50*1024*1024) for _ in range(5)]; input()'
dmesg | tail
3. Filesystems and Storage
Core Concepts
Virtual Filesystem (VFS)

Inodes

Hard links vs symbolic links

Mount points

Permissions and ownership

tmpfs

Overlay filesystems

Learning Resources
Linux Kernel Documentation: Filesystems
https://docs.kernel.org/filesystems/

The Linux Filesystem Explained
https://tldp.org/LDP/Linux-Filesystem-Hierarchy/html/

OverlayFS Documentation
https://www.kernel.org/doc/html/latest/filesystems/overlayfs.html

Practical Experiments
stat file.txt
ls -i file.txt
ln file.txt hardlink.txt
ln -s file.txt symlink.txt
df -h
du -sh *
mount
tmpfs:

mount -t tmpfs tmpfs /mnt
4. Kernel Interfaces: /proc and /sys
Core Concepts
procfs: runtime process and kernel state

sysfs: kernel objects and hardware

Kernel tunables via sysctl

Learning Resources
procfs documentation
https://man7.org/linux/man-pages/man5/proc.5.html

sysfs documentation
https://www.kernel.org/doc/html/latest/filesystems/sysfs.html

Practical Experiments
cat /proc/cpuinfo
cat /proc/self/status
cat /proc/uptime
ls /sys/class/net
sysctl -a | head
5. Control Groups (cgroups) and Namespaces
This is the foundation of containers.

Core Concepts
Namespaces: PID, NET, MNT, UTS, IPC, USER

cgroups v1 vs v2

Resource limits and accounting

Isolation vs virtualization

Learning Resources
Linux Kernel Documentation: cgroups v2
https://docs.kernel.org/admin-guide/cgroup-v2.html

How Containers Work (excellent practical repo)
https://github.com/ivanmorenoj/how-containers-work

Baeldung: cgroups and namespaces
https://www.baeldung.com/linux/cgroups-and-namespaces

Practical Experiments
Namespaces:

lsns
unshare --pid --fork --mount-proc bash
ps aux
Network namespace:

ip netns add testns
ip netns exec testns bash
ip addr
cgroups:

mkdir /sys/fs/cgroup/test
echo $$ > /sys/fs/cgroup/test/cgroup.procs
echo 50000000 > /sys/fs/cgroup/test/memory.max
6. Linux Networking Internals
Core Concepts
Network interfaces

Routing tables

ARP

TCP states

Netfilter (iptables/nftables)

Bridges and veth pairs

Learning Resources
Linux Advanced Routing & Traffic Control
https://lartc.org/

iproute2 documentation
https://man7.org/linux/man-pages/man8/ip.8.html

Docker networking internals
https://docs.docker.com/network/

Practical Experiments
ip addr
ip route
ss -tulpn
tcpdump -i any
veth pair:

ip link add veth0 type veth peer name veth1
7. Boot Process and systemd
Core Concepts
BIOS vs UEFI

GRUB

initramfs

systemd targets

Unit dependencies

journald

Learning Resources
systemd documentation
https://www.freedesktop.org/wiki/Software/systemd/

Linux boot process explained
https://www.kernel.org/doc/html/latest/admin-guide/booting.html

Practical Experiments
systemctl list-units
systemctl list-dependencies multi-user.target
journalctl -b
8. Security Model
Core Concepts
Discretionary Access Control (DAC)

Capabilities

setuid

AppArmor / SELinux

PAM

Learning Resources
Linux Capabilities Explained
https://man7.org/linux/man-pages/man7/capabilities.7.html

AppArmor documentation
https://gitlab.com/apparmor/apparmor/-/wikis/home

Practical Experiments
getcap /bin/ping
setcap cap_net_raw+ep ./binary
aa-status
9. Observability and Debugging
Core Concepts
System observability

Profiling vs tracing

Blocking vs CPU-bound behavior

Learning Resources
Brendan Gregg: Linux Observability
https://www.brendangregg.com/observability.html

perf documentation
https://perf.wiki.kernel.org/

Practical Experiments
top
htop
strace -p <pid>
perf top
Suggested Lab Challenges
Build a minimal container using unshare

Trigger and analyze an OOM kill

Limit CPU and memory using cgroups

Debug a stuck process using strace

Create a network namespace and route traffic manually

Observe overlay filesystem behavior in Docker

Recommended Books
Linux Kernel Development – Robert Love

Understanding the Linux Kernel – O’Reilly

Linux Performance Tools – Brendan Gregg

Container Security – Liz Rice

Final Notes
Linux expertise comes from experimentation.
Break things.
Observe the kernel.
Read /proc.
Understand why tools behave the way they do.

This guide is meant to turn Linux from a black box into a transparent system.

End of guide.

