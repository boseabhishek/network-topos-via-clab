# Linux Network Namespaces Lab

[![Open in GitHub Codespaces](../.github/images/open-in-codespaces.svg)](https://codespaces.new/ciscoittech/containerlab-free-labs?devcontainer_path=linux-network-namespaces/.devcontainer/devcontainer.json)

**Difficulty**: ⭐ Beginner
**Estimated Time**: 30 minutes
**Prerequisites**: Basic Linux command line knowledge

## Lab Objectives

Understand how network namespaces work - the foundation of containerlab and Docker networking:

- ✅ What are Linux network namespaces?
- ✅ How containers get isolated networking
- ✅ Virtual Ethernet (veth) pairs
- ✅ Basic IP routing between namespaces
- ✅ How containerlab creates network topologies

## Topology

A star: one router in the middle, and each host on its own point-to-point subnet.
Every packet between two hosts has to cross the router.

```
                    ┌────────┐
                    │ host1  │
                    │  .10   │
                    └───┬────┘
                        │ eth1
                        │  10.0.1.0/24
                        │ eth1
┌────────┐ eth1   eth3 ┌┴───────┐ eth2   eth1 ┌────────┐
│ host2  ├─────────────┤ router ├─────────────┤ host3  │
│  .20   │ 10.0.3.0/24 │   .1   │ 10.0.2.0/24 │  .10   │
└────────┘             └────────┘             └────────┘
```

### Container Details

| Container | Interface | IP Address    | Role |
|-----------|-----------|---------------|------|
| host1     | eth1      | 10.0.1.10/24  | End host on subnet 10.0.1.0/24 |
| host2     | eth1      | 10.0.3.20/24  | End host on subnet 10.0.3.0/24 |
| host3     | eth1      | 10.0.2.10/24  | End host on subnet 10.0.2.0/24 |
| router    | eth1      | 10.0.1.1/24   | Gateway for host1 |
| router    | eth2      | 10.0.2.1/24   | Gateway for host3 |
| router    | eth3      | 10.0.3.1/24   | Gateway for host2 |

Each host has a static route to each of the other two subnets, with the router as
the next hop. There is no lab default route.

> **Why no shared LAN?** A containerlab link is a veth pair, a point-to-point cable
> with exactly two ends, so one router interface can't be cabled to two hosts.
> Putting two hosts on one segment would need a bridge node, and containerlab's
> `kind: bridge` requires a Linux bridge that already exists on the host.
> Giving each host its own subnet avoids that, and makes every host-to-host packet
> go through the router.
>
> **About `eth0`:** containerlab also gives every container an `eth0` on its
> management network (`172.20.21.0/24` for this lab), and that is where each
> container's `default` route points. It isn't part of the lab topology.

## Quick Start

### Option 1: VS Code Devcontainer (Recommended)

```bash
cd linux-network-namespaces
code .
# Click "Reopen in Container" when prompted
```

Once inside the devcontainer:
```bash
./scripts/deploy.sh
./scripts/validate.sh
```

### Option 2: Local Deployment

```bash
cd linux-network-namespaces
sudo containerlab deploy -t topology.clab.yml

# Access containers
docker exec -it clab-netns-basics-host1 sh

# Run validation
./scripts/validate.sh

# Cleanup
sudo containerlab destroy -t topology.clab.yml
```

## Lab Exercises

### Exercise 1: Understanding Network Namespaces

**What are network namespaces?**

Linux network namespaces provide isolated network stacks. Each namespace has:
- Its own network interfaces
- Its own IP addresses
- Its own routing table
- Its own firewall rules

**How do containers use namespaces?**

When containerlab (or Docker) creates a container, it:
1. Creates a new network namespace
2. Creates a virtual Ethernet (veth) pair
3. Puts one end in the container's namespace
4. Puts the other end on the host or in another namespace

### Exercise 2: Explore a Container's Network Namespace

Access host1:

```bash
docker exec -it clab-netns-basics-host1 sh
```

Inside the container, check the network interfaces:

```bash
ip addr show
```

**Expected Output**:
- `lo` - Loopback interface
- `eth0` - containerlab management interface (172.20.21.x)
- `eth1` - Virtual Ethernet interface connected to the router's `eth1` (10.0.1.10/24)

Check the routing table:

```bash
ip route show
```

**Expected Output** (route order and the management IP may differ):
```
default via 172.20.21.1 dev eth0
10.0.1.0/24 dev eth1 scope link  src 10.0.1.10
10.0.2.0/24 via 10.0.1.1 dev eth1
10.0.3.0/24 via 10.0.1.1 dev eth1
172.20.21.0/24 dev eth0 scope link  src 172.20.21.x
```

**Questions**:
- The `default` route goes out `eth0`, not toward the router. Where does that route come from?
- Why does `10.0.1.0/24` have no `via` (who added that route)?
- What would happen to a ping to `10.0.4.1`, a subnet with no static route?

### Exercise 3: Virtual Ethernet (veth) Pairs

From the **host machine** (not inside a container), find the veth pairs:

```bash
# On Mac, this won't work directly - use Linux VM or devcontainer
docker network inspect bridge
```

**In the devcontainer**:

```bash
ip link show type veth
```

**Expected**: Multiple veth pairs created by containerlab.

**How it works**:
- veth pairs are like a virtual cable
- One end is in the container (e.g., `eth1`)
- Other end is on the host or in another container
- Packets sent to one end appear on the other end

### Exercise 4: Test Connectivity

From host1, ping other hosts:

```bash
docker exec clab-netns-basics-host1 ping -c 3 10.0.1.1   # router (eth1, same subnet)
docker exec clab-netns-basics-host1 ping -c 3 10.0.3.20  # host2 (via router)
docker exec clab-netns-basics-host1 ping -c 3 10.0.2.10  # host3 (via router)
```

**Questions**:
- Which of these pings never leaves host1's own subnet?
- host2 and host3 are each one hop away from the router. Why does host1 need the router to reach either of them?
- host1 can also ping `10.0.3.1` and `10.0.2.1`, the router's other interfaces. Why does that work?

### Exercise 5: IP Forwarding on the Router

Check if IP forwarding is enabled on the router:

```bash
docker exec clab-netns-basics-router sysctl net.ipv4.ip_forward
```

**Expected Output**: `net.ipv4.ip_forward = 1`

**What does this do?**

IP forwarding allows the router to forward packets between different subnets. Without it, packets from host1 destined for host3 would be dropped.

Try disabling it:

```bash
docker exec clab-netns-basics-router sysctl -w net.ipv4.ip_forward=0
```

Now try to ping host3 from host1:

```bash
docker exec clab-netns-basics-host1 ping -c 2 10.0.2.10
```

**Expected**: Ping fails! A ping to host2 (`10.0.3.20`) fails too, because every
host-to-host path crosses the router. A ping to the router itself (`10.0.1.1`)
still works, since the router is only receiving that packet, not forwarding it.

Re-enable forwarding:

```bash
docker exec clab-netns-basics-router sysctl -w net.ipv4.ip_forward=1
```

### Exercise 6: Routing Tables

On host3, check the routing table:

```bash
docker exec clab-netns-basics-host3 ip route show
```

**Expected Output** (route order and the management IP may differ):
```
default via 172.20.21.1 dev eth0
10.0.1.0/24 via 10.0.2.1 dev eth1
10.0.2.0/24 dev eth1 scope link  src 10.0.2.10
10.0.3.0/24 via 10.0.2.1 dev eth1
172.20.21.0/24 dev eth0 scope link  src 172.20.21.x
```

**Explanation**:
- Direct (connected) route to 10.0.2.0/24, host3's own subnet
- Routes to 10.0.1.0/24 (host1) and 10.0.3.0/24 (host2) via the router (10.0.2.1)
- `default` and `172.20.21.0/24` belong to containerlab's management network on `eth0`

**Questions**:
- What happens if you delete the route to 10.0.1.0/24? (Troubleshooting Exercise 2 below tries this.)
- How does host3 know to send packets to the router?
- The router has no static routes at all. Run `ip route show` on it. Why doesn't it need any?

### Exercise 7: Packet Capture

Capture packets on host1's eth1 interface:

```bash
docker exec clab-netns-basics-host1 sh -c "apk add tcpdump && tcpdump -i eth1 -c 5"
```

While tcpdump is running, from another terminal ping the router:

```bash
docker exec clab-netns-basics-host1 ping -c 3 10.0.1.1
```

**Expected Output**: ICMP echo request and reply packets.

**Questions**:
- What is the source and destination MAC address?
- Why do you see both request and reply?

## Validation Tests

Run automated validation:

```bash
./scripts/validate.sh
```

**Expected Results**: 5/5 tests passed

Tests verify:
1. host1 can ping its gateway, router eth1 (10.0.1.1)
2. host2 can ping its gateway, router eth3 (10.0.3.1)
3. host1 can ping host2 (10.0.3.20) via the router
4. IP forwarding enabled on router
5. host1 can ping host3 (10.0.2.10) via the router

## Key Linux Networking Commands

| Command | Description |
|---------|-------------|
| `ip addr show` | Show IP addresses on all interfaces |
| `ip route show` | Show routing table |
| `ip link show` | Show network interfaces |
| `ping <ip>` | Test connectivity to another host |
| `traceroute <ip>` | Show path packets take (not in Alpine by default) |
| `tcpdump -i <interface>` | Capture packets on interface |
| `sysctl net.ipv4.ip_forward` | Check/set IP forwarding |

## How Containerlab Uses This

Containerlab creates network topologies by:

1. **Creating containers**: Each node becomes a separate network namespace
2. **Creating veth pairs**: Virtual cables connecting containers
3. **Configuring IPs**: Assigning IP addresses to interfaces
4. **Setting up routing**: Configuring routing between subnets (if needed)

**Why is this powerful?**

- **Lightweight**: No VMs needed, just Linux namespaces
- **Fast**: Containers start in seconds vs minutes for VMs
- **Flexible**: Can create complex topologies easily
- **Portable**: Works on any Linux system with Docker

## Common Issues

### Cannot ping between containers

**Possible causes**:
- IP addresses not configured
- No route to destination
- Firewall blocking packets

**Check**:
```bash
docker exec <container> ip addr show
docker exec <container> ip route show
```

### IP forwarding not working

**Possible causes**:
- `net.ipv4.ip_forward = 0` on router
- An end host is missing its static route to the destination subnet. The hosts
  have no lab default route, so they send unknown subnets out `eth0` to the
  management network instead of to the router.

**Fix**:
```bash
docker exec <router> sysctl -w net.ipv4.ip_forward=1
```

---

## Try with Damira AI

Stuck on this lab? [Damira AI](https://damiraai.com) can help. Try these prompts (free, no credit card):

- "I set up IP forwarding on my Linux router but host1 still can't ping host3. Here's my routing table: [paste ip route output]"
- "What's the difference between a veth pair and a bridge interface?"
- "Why do I need IP forwarding enabled for routing between namespaces?"

---

## Troubleshooting Exercises

Practice diagnosing and fixing real issues:

### Exercise 1: Disable IP Forwarding

**Break it:** `docker exec clab-netns-basics-router sysctl -w net.ipv4.ip_forward=0`

**Symptom:** `docker exec clab-netns-basics-host1 ping -c 2 10.0.2.10` times out, so host1 can no longer reach host3 (or host2), but it can still ping the router at `10.0.1.1`

**Fix it:** Diagnose the issue and restore connectivity

**Verify:** `docker exec clab-netns-basics-host1 ping -c 3 10.0.2.10` succeeds

### Exercise 2: Remove a Route

**Break it:** `docker exec clab-netns-basics-host3 ip route del 10.0.1.0/24`

**Symptom:** host1 ↔ host3 is broken in both directions (`ping` from either side times out), yet host3 can still ping host2 (`10.0.3.20`), and host1 can still ping host2. host1's echo requests *do* reach host3, but host3 has no route back to 10.0.1.0/24, so its replies go out the `eth0` default route and are lost. Try `tcpdump -i eth1` on host3 while host1 pings it: you'll see requests come in and no replies go out.

**Fix it:** Identify which host lost its route and add it back

**Verify:** `docker exec clab-netns-basics-host1 ping -c 3 10.0.2.10` and `docker exec clab-netns-basics-host3 ping -c 3 10.0.1.10` both succeed

---

## Cleanup

```bash
./scripts/cleanup.sh
```

Or manually:
```bash
sudo containerlab destroy -t topology.clab.yml
```

## Next Steps

Now that you understand network namespaces, try:
- **OSPF Basics** - Learn routing protocols using FRR routers
- **BGP eBGP Basics** - Learn internet routing with BGP
- Build your own topology with containerlab!

## Resources

- [Linux Network Namespaces](https://man7.org/linux/man-pages/man7/network_namespaces.7.html)
- [Containerlab Documentation](https://containerlab.dev/)
- [Understanding veth Pairs](https://man7.org/linux/man-pages/man4/veth.4.html)
