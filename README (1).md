# Static Routing using SDN (Mininet + OpenFlow)

## 📌 Objective
To implement static routing using Software Defined Networking (SDN) concepts by manually installing flow rules in OpenFlow switches using Mininet and the Ryu SDN controller.

---

## 🧠 Concept

In traditional networks, routing decisions are made by the devices themselves. In **SDN (Software Defined Networking)**, the control plane is separated from the data plane. Routing decisions are centralized in a **controller**, which programs the forwarding rules into switches using the **OpenFlow** protocol.

In this project, **static routing** is achieved by:
1. Manually installing OpenFlow flow rules using `ovs-ofctl`
2. Alternatively, using the Ryu controller (`static_routing.py`) to install rules programmatically when each switch connects

---

## 🖥️ Topology

Linear topology with **3 switches** and **3 hosts**:

```
h1 ── s1 ── s2 ── s3 ── h3
            |
            h2
```

| Host | Connected Switch | Port |
|------|-----------------|------|
| h1   | s1              | 1    |
| h2   | s2              | 2    |
| h3   | s3              | 2    |

| Link  | Switch A | Port | Switch B | Port |
|-------|----------|------|----------|------|
| s1–s2 | s1       | 2    | s2       | 1    |
| s2–s3 | s2       | 3    | s3       | 1    |

---

## ⚙️ Implementation

### Step 1: Start default Mininet (single switch, 2 hosts)

```bash
sudo mn
```

**Output — Network created with h1, h2 and switch s1:**

![Mininet default topology start](screenshots/Screenshot_2026-04-18_000440.png)

---

### Step 2: Verify topology with `net` and run `pingall`

```
mininet> net
mininet> pingall
```

**Output — h1 and h2 connected through s1, pingall shows 0% drop:**

![Default topology net and pingall](screenshots/Screenshot_2026-04-18_000557.png)

---

### Step 3: Start linear topology with 3 switches (remote controller attempt)

```bash
sudo mn --topo linear,3 --controller remote --mac
```

**Output — 3 switches (s1, s2, s3) and 3 hosts created; remote controller unreachable (expected without Ryu running):**

![Linear 3 topology with remote controller](screenshots/Screenshot_2026-04-18_001732.png)

---

### Step 4: Start Ryu controller with static_routing.py

In a separate terminal:

```bash
ryu-manager static_routing.py --ofp-tcp-listen-port 6633 --verbose
```

**Output — Ryu controller running; Switch 1 connected, DPID = 1:**

![Ryu controller running Switch 1 connected](screenshots/Screenshot_2026-04-18_003915.png)

---

### Step 5: Connect Mininet to Ryu controller on port 6633

```bash
sudo mn --topo linear,3 --controller=remote,ip=127.0.0.1,port=6633 --mac
```

**Output — All 3 switches and 3 hosts created; connected to Ryu on port 6633:**

![Mininet connected to Ryu on port 6633](screenshots/Screenshot_2026-04-18_003943.png)

---

### Step 6: Ryu controller — static_routing.py code running (s3 flows installed)

The controller installs flow rules per switch on connect. Below shows the s3 (dpid=3) section of the code and the confirmation message "Switch 3 connected":

![Ryu static_routing s3 flow rules and Switch 3 connected](screenshots/Screenshot_2026-04-17_235725.png)

---

### Step 7: View installed flow rules (`dump-flows`)

```
mininet> sh ovs-ofctl dump-flows s1
```

**Output — Detailed flow entries showing ICMP rules with MAC/IP matches and output actions installed by Ryu:**

![dump-flows showing all installed flow rules](screenshots/Screenshot_2026-04-18_231709.png)

---

## 🔁 Regression Testing — Manual Flow Installation

After deleting all controller-installed flows, static flows were reinstalled manually using `ovs-ofctl add-flow`, followed by `pingall`:

```
mininet> sh ovs-ofctl add-flow s1 in_port=1,actions=output:2
mininet> sh ovs-ofctl add-flow s1 in_port=2,actions=output:1

mininet> sh ovs-ofctl add-flow s2 in_port=1,actions=output:2,output:3
mininet> sh ovs-ofctl add-flow s2 in_port=2,actions=output:1,output:3
mininet> sh ovs-ofctl add-flow s2 in_port=3,actions=output:1,output:2

mininet> sh ovs-ofctl add-flow s3 in_port=1,actions=output:2
mininet> sh ovs-ofctl add-flow s3 in_port=2,actions=output:1

mininet> pingall
```

**Output — All flows reinstalled manually; pingall confirms 0% dropped (6/6 received):**

![Manual add-flow and final pingall 0% drop](screenshots/Screenshot_2026-04-18_234140.png)

---

## ✅ Final Result — pingall with Ryu Controller

After Ryu controller installs flows automatically on switch connect:

```
mininet> pingall
```

**Output — All hosts reach each other: 0% dropped (6/6 received):**

![Final pingall 0% dropped 6/6 received](screenshots/Screenshot_2026-04-18_231136.png)

---

## 🐍 Ryu Controller — Flow Logic Summary

The file `static_routing.py` installs flows automatically when each switch connects via `EventOFPSwitchFeatures`:

| Switch (dpid) | in_port | Actions            |
|---------------|---------|--------------------|
| s1 (dpid=1)   | 1       | output:2           |
| s1 (dpid=1)   | 2       | output:1           |
| s2 (dpid=2)   | 1       | output:2, output:3 |
| s2 (dpid=2)   | 2       | output:1, output:3 |
| s2 (dpid=2)   | 3       | output:1, output:2 |
| s3 (dpid=3)   | 1       | output:2           |
| s3 (dpid=3)   | 2       | output:1           |

---

## ✅ Results Summary

| Test                                      | Result          |
|-------------------------------------------|-----------------|
| Default Mininet (2 hosts, 1 switch)       | 0% drop (2/2)   |
| Linear 3-switch topology — Ryu auto-flow  | 0% drop (6/6)   |
| After deleting all flows (regression)     | 100% drop       |
| After reinstalling flows manually         | 0% drop (6/6)   |

- ✅ Static routing successfully implemented via Ryu controller
- ✅ Static routing successfully implemented via manual `ovs-ofctl` commands
- ✅ Flow rules verified with `ovs-ofctl dump-flows`
- ✅ Regression testing passed (delete → fail → reinstall → pass)

---

## 📁 File Structure

```
Pramiti/
├── static_routing.py        # Ryu SDN controller application
├── commands.txt             # All Mininet/OVS commands used
├── README.md                # This report
└── screenshots/
    ├── Screenshot_2026-04-17_235725.png   # Ryu s3 flow code + Switch 3 connected
    ├── Screenshot_2026-04-18_000440.png   # sudo mn default topology start
    ├── Screenshot_2026-04-18_000557.png   # net + pingall (2 hosts, 0% drop)
    ├── Screenshot_2026-04-18_001732.png   # linear,3 remote controller attempt
    ├── Screenshot_2026-04-18_003915.png   # Ryu running, Switch 1 DPID=1
    ├── Screenshot_2026-04-18_003943.png   # Mininet connected to Ryu port 6633
    ├── Screenshot_2026-04-18_231136.png   # Final pingall 0% drop (6/6)
    ├── Screenshot_2026-04-18_231709.png   # dump-flows output
    └── Screenshot_2026-04-18_234140.png   # Manual add-flow + pingall 0% drop
```

---

## 💡 Notes

- The `--mac` flag assigns simple MAC addresses (00:00:00:00:00:01, etc.) for easier debugging
- Switch s2 uses flood-style static rules (sends to all other ports) since it connects to 3 devices
- The Ryu controller listens on port **6633** (`--ofp-tcp-listen-port 6633`)
- Mininet connects to the Ryu controller using `--controller=remote,ip=127.0.0.1,port=6633`
- Manual flow installation via `ovs-ofctl` was demonstrated as a regression/fallback test
