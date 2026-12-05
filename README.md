<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=230&section=header&text=HSRP%20%26%20VRRP&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=Gateway%20Redundancy%20%C2%B7%20Interface%20Tracking%20%C2%B7%20NAT%20Overload%20%C2%B7%20Failover%20Tests&descSize=20&descAlignY=60" width="100%" alt="banner"/>

<a href="https://github.com/mlungisi707/enterprise-gateway-redundancy-hsrp-vrrp-nat">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&duration=3200&pause=900&color=1F6FEB&center=true&vCenter=true&width=900&height=50&lines=HSRP+%26+VRRP+Gateway+Redundancy;Two+Gateways+%C2%B7+One+Virtual+IP;Failover+Tested+with+Real+PCs;Interface+Tracking+%2B+NAT+Overload;Every+Claim+Backed+by+a+Screenshot" alt="Rotating title banner"/>
</a>

![Platform](https://img.shields.io/badge/Platform-Ping%20My%20Network-0A66C2?style=for-the-badge)
![HSRP](https://img.shields.io/badge/HSRP-Cisco%20Proprietary-2EA44F?style=for-the-badge)
![VRRP](https://img.shields.io/badge/VRRP-IETF%20Standard-8957E5?style=for-the-badge)
![Tracking](https://img.shields.io/badge/Tracking-Uplink%20Failover-D73A49?style=for-the-badge)
![NAT](https://img.shields.io/badge/NAT-PAT%20Overload-F08C00?style=for-the-badge)
![Evidence](https://img.shields.io/badge/Evidence-24%20Screenshots-1F6FEB?style=for-the-badge)

**Two gateway routers share one virtual IP so three PCs keep working when a router or an uplink fails. HSRP and VRRP are built, broken and measured side by side, and every claim below is backed by a screenshot.**

</div>

---

## 📑 Contents

1. [Network design](#-01--network-design)
2. [Foundation](#-02--foundation)
3. [HSRP](#-03--hsrp)
4. [The return path problem and the NAT fix](#-04--the-return-path-problem-and-the-nat-fix)
5. [HSRP failure tests](#-05--hsrp-failure-tests)
6. [VRRP migration](#-06--vrrp-migration)
7. [VRRP failure tests and comparison](#-07--vrrp-failure-tests-and-comparison)
8. [Troubleshooting matrix](#-08--troubleshooting-matrix)
9. [Design decisions and notes](#-09--design-decisions-and-notes)
10. [Repository structure](#-repository-structure)

---

## 🎯 At a glance

| Skill | What was built | Proof |
|---|---|---|
| First hop redundancy design | Two gateways share virtual IP `192.168.1.1` for three PCs, with two uplinks to a simulated internet | Figures 01 to 03 |
| HSRP | Active and standby election, priority 110 and 100, preempt, virtual MAC seen from a PC | Figures 04 to 06 |
| NAT overload | A return path problem was found and fixed with PAT on both gateways | Figures 07 to 10 |
| Failure testing | LAN link, uplink and hard failure tests, timed with ping | Figures 11 to 15, 21 to 24 |
| VRRP migration | A duplicate virtual IP was created on purpose, then a clean migration | Figures 16 to 20 |
| Protocol comparison | Measured failover: HSRP lost 7 packets, VRRP lost 3 | Figures 15 and 23 |

---

## 🧭 01 · Network design

![Section](https://img.shields.io/badge/One%20Virtual%20IP%20%C2%B7%20Two%20Gateways%20%C2%B7%20Three%20PCs-0A66C2?style=for-the-badge)

**What it is.** A small enterprise LAN with two gateway routers, **GW-R1** and **GW-R2**, connected to one Layer 2 switch, **Core-Switch**. Three PCs use the virtual IP `192.168.1.1` as their default gateway. Each gateway has its own uplink to **Internet-Sim**, a router that stands in for the internet and owns the test address `8.8.8.8`.

<p align="center">
  <img src="images/01-topology.png" alt="Lab topology with port names and subnets" width="95%">
</p>
<p align="center"><em>Figure 01 · Seven nodes: Internet-Sim at the top, GW-R1 and GW-R2 in the middle, Core-Switch below them and PC-A, PC-B and PC-C at the bottom. Every link shows its port names and subnet label.</em></p>

### Cabling

| # | From | To | Subnet |
|---|---|---|---|
| 1 | GW-R1 G0/0 | Core-Switch G0/1 | `192.168.1.0/24` |
| 2 | GW-R2 G0/0 | Core-Switch G0/2 | `192.168.1.0/24` |
| 3 | PC-A F0 | Core-Switch F0/1 | `192.168.1.0/24` |
| 4 | PC-B F0 | Core-Switch F0/2 | `192.168.1.0/24` |
| 5 | PC-C F0 | Core-Switch F0/3 | `192.168.1.0/24` |
| 6 | GW-R1 G0/1 | Internet-Sim G0/0 | `203.0.113.0/30` |
| 7 | GW-R2 G0/1 | Internet-Sim G0/1 | `203.0.113.4/30` |

### Addressing

| Device | Interface | Address |
|---|---|---|
| GW-R1 | G0/0 | `192.168.1.2/24` |
| GW-R1 | G0/1 | `203.0.113.1/30` |
| GW-R2 | G0/0 | `192.168.1.3/24` |
| GW-R2 | G0/1 | `203.0.113.5/30` |
| Internet-Sim | G0/0 | `203.0.113.2/30` |
| Internet-Sim | G0/1 | `203.0.113.6/30` |
| Internet-Sim | Loopback0 | `8.8.8.8/32` |
| PC-A, PC-B, PC-C | F0 | `192.168.1.10`, `.11`, `.12` with gateway `192.168.1.1` |
| Virtual gateway | HSRP or VRRP group 1 | `192.168.1.1` |

---

## 🧱 02 · Foundation

![Section](https://img.shields.io/badge/Static%20Addressing%20%C2%B7%20Dual%20Uplinks%20%C2%B7%20Base%20Tests-0E8A6D?style=for-the-badge)

**What it is.** Before any redundancy protocol, the base network was built and tested: addresses on every interface, a default route on each gateway, and static addresses on the PCs.

<p align="center">
  <img src="images/02-base-network-gw-r1.png" alt="GW-R1 interfaces and pings" width="95%">
</p>
<p align="center"><em>Figure 02 · GW-R1 shows both interfaces up with <code>192.168.1.2</code> and <code>203.0.113.1</code>. It reaches <code>8.8.8.8</code> and its partner <code>192.168.1.3</code> with 100 percent success.</em></p>

<p align="center">
  <img src="images/03-pc-addressing.png" alt="PC-A addressing and pings to PC-B and PC-C" width="95%">
</p>
<p align="center"><em>Figure 03 · PC-A has <code>192.168.1.10</code>, mask <code>255.255.255.0</code> and gateway <code>192.168.1.1</code>. It gets replies from PC-B at <code>.11</code> and PC-C at <code>.12</code>.</em></p>

---

## 📬 03 · HSRP

![Section](https://img.shields.io/badge/HSRP%20%C2%B7%20Active%20and%20Standby%20%C2%B7%20Virtual%20MAC-2EA44F?style=for-the-badge)

**What it is.** HSRP is Cisco's first hop redundancy protocol. The two gateways agree on one virtual IP and one virtual MAC. One router is **Active** and answers for the virtual IP. The other is **Standby** and waits. GW-R1 gets priority 110 and GW-R2 keeps the default 100, so GW-R1 is preferred. Both use `preempt`, so GW-R1 takes the role back after a repair.

```text
! GW-R1                               ! GW-R2
interface GigabitEthernet0/0          interface GigabitEthernet0/0
 standby 1 ip 192.168.1.1              standby 1 ip 192.168.1.1
 standby 1 priority 110                standby 1 preempt
 standby 1 preempt
```

<p align="center">
  <img src="images/04-hsrp-gw-r1-active.png" alt="GW-R1 HSRP active" width="95%">
</p>
<p align="center"><em>Figure 04 · GW-R1 is <code>Active</code> with priority 110 and <code>P</code> for preempt, and its standby peer is <code>192.168.1.3</code>. The second command shows hello 3 sec, hold 10 sec and preemption enabled.</em></p>

<p align="center">
  <img src="images/05-hsrp-gw-r2-standby.png" alt="GW-R2 HSRP standby" width="95%">
</p>
<p align="center"><em>Figure 05 · GW-R2 is <code>Standby</code> with priority 100 and sees GW-R1 (<code>192.168.1.2</code>) as the Active router.</em></p>

> **The idea to remember.** The PCs never change anything when a gateway fails. They keep asking for `192.168.1.1`, and the answer comes from whichever router is Active.

<p align="center">
  <img src="images/06-hsrp-pc-virtual-mac.png" alt="PC-A pings and ARP table showing the HSRP virtual MAC" width="95%">
</p>
<p align="center"><em>Figure 06 · PC-A gets replies from <code>192.168.1.1</code> (<code>TTL=255</code>, the router itself) and from <code>8.8.8.8</code> (<code>TTL=254</code>, one router hop away). Its ARP table maps <code>192.168.1.1</code> to <code>00-00-0c-07-ac-01</code>, the HSRP virtual MAC.</em></p>

---

## 🔎 04 · The return path problem and the NAT fix

![Section](https://img.shields.io/badge/Return%20Path%20%C2%B7%20NAT%20Overload%20%C2%B7%20Root%20Cause-8957E5?style=for-the-badge)

**What it is.** The first failure test exposed a problem that HSRP cannot fix on its own. After GW-R1's LAN link failed, GW-R2 became Active, but pings to `8.8.8.8` kept timing out.

### Before

Internet-Sim had static return routes for the LAN: the main one through GW-R1 and a backup through GW-R2. The backup never activated, because GW-R1's uplink was still up. Replies went to GW-R1, which could no longer deliver them.

<p align="center">
  <img src="images/07-return-route-cause.png" alt="Internet-Sim static routes" width="95%">
</p>
<p align="center"><em>Figure 07 · Internet-Sim has two static routes for <code>192.168.1.0/24</code>: the main one via <code>203.0.113.1</code> (GW-R1) and a backup via <code>203.0.113.5</code> with the higher number 10. All three interfaces are up.</em></p>

<p align="center">
  <img src="images/08-packet-loss-before-nat.png" alt="PC-A packet loss before NAT" width="95%">
</p>
<p align="center"><em>Figure 08 · Before the fix, PC-A sent 54 packets and lost 21 (38 percent) after GW-R1's LAN link failed. Many <code>Request timed out</code> lines are visible, and the ARP entry for <code>192.168.1.1</code> never changed.</em></p>

### After

Both gateways now translate the LAN addresses to their own uplink address (PAT). Replies always return to the gateway that sent the request, and Internet-Sim needs no routes to the LAN at all.

```text
ip access-list standard NAT-LAN
 permit 192.168.1.0 0.0.0.255
interface GigabitEthernet0/0
 ip nat inside
interface GigabitEthernet0/1
 ip nat outside
ip nat inside source list NAT-LAN interface GigabitEthernet0/1 overload
```

<p align="center">
  <img src="images/09-nat-translation-gw-r1.png" alt="NAT translation on GW-R1" width="95%">
</p>
<p align="center"><em>Figure 09 · GW-R1's NAT table turns <code>192.168.1.10</code> into <code>203.0.113.1</code> on its way to <code>8.8.8.8</code>.</em></p>

<p align="center">
  <img src="images/10-internet-sim-no-static-routes.png" alt="Internet-Sim routing table with no LAN route" width="95%">
</p>
<p align="center"><em>Figure 10 · Internet-Sim now knows only its connected networks: <code>8.8.8.8/32</code>, <code>203.0.113.0/30</code> and <code>203.0.113.4/30</code>. There is no route to <code>192.168.1.0/24</code>.</em></p>

> **The idea to remember.** A gateway that answers for the virtual IP also needs the internet side to send replies back to it. NAT makes that automatic.

---

## 💥 05 · HSRP failure tests

![Section](https://img.shields.io/badge/Preempt%20%C2%B7%20Interface%20Tracking%20%C2%B7%20Hard%20Failure-D73A49?style=for-the-badge)

**What it is.** Three tests, each with a continuous ping from PC-A to `8.8.8.8`. Interface tracking was added on both gateways: if the uplink goes down, the router lowers its priority by 20 (110 becomes 90), so the other gateway takes over.

```text
track 1 interface GigabitEthernet0/1 line-protocol
interface GigabitEthernet0/0
 standby 1 track 1 decrement 20
```

### Test 1 · The Active router's LAN link fails

<p align="center">
  <img src="images/11-hsrp-lan-failover.png" alt="PC-A ping statistics during LAN failover" width="95%">
</p>
<p align="center"><em>Figure 11 · GW-R1's LAN interface was shut down during a continuous ping. PC-A sent 51 packets and received 51. The ARP entry for <code>192.168.1.1</code> still shows <code>00-00-0c-07-ac-01</code>, so the PC changed nothing.</em></p>

### Test 2 · The uplink fails and tracking hands the role over

<p align="center">
  <img src="images/12-hsrp-tracking-priority-90.png" alt="HSRP tracking lowers priority to 90" width="95%">
</p>
<p align="center"><em>Figure 12 · After GW-R1's uplink was shut down, the log shows the track object going <code>Up -> Down</code> and HSRP moving <code>Active -> Speak -> Standby</code>. <code>show standby br</code> shows priority <b>90</b>.</em></p>

<p align="center">
  <img src="images/13-hsrp-tracking-no-loss.png" alt="PC-A ping statistics during uplink failure" width="95%">
</p>
<p align="center"><em>Figure 13 · During the uplink failure PC-A sent 59 packets and received 59.</em></p>

### Test 3 · Hard failure, with no warning

A shutdown on the router's own interface is a polite failure, because the router announces that it is leaving. A real failure gives no warning, so this test cuts the switch port that connects GW-R1, and the ping uses `-w 1000` so that each lost packet counts as about one second.

<p align="center">
  <img src="images/14-hsrp-hard-failure-nat-gw-r2.png" alt="GW-R2 active with NAT translation after hard failure" width="95%">
</p>
<p align="center"><em>Figure 14 · GW-R2 is <code>Active</code> with standby <code>unknown</code>, and its own NAT table shows <code>192.168.1.10</code> translated to <code>203.0.113.5</code>, its uplink address.</em></p>

<p align="center">
  <img src="images/15-hsrp-hard-failure-7-lost.png" alt="PC-A statistics for HSRP hard failure" width="95%">
</p>
<p align="center"><em>Figure 15 · HSRP hard failure: 251 packets sent, 244 received, <b>7 lost</b>.</em></p>

---

## 🔁 06 · VRRP migration

![Section](https://img.shields.io/badge/VRRP%20%C2%B7%20Duplicate%20VIP%20%C2%B7%20Clean%20Migration-F08C00?style=for-the-badge)

**What it is.** VRRP is the open IETF standard that does the same job as HSRP, so it works across vendors. The roles are called **Master** and **Backup**. The migration was done twice: first the wrong way on purpose, then the right way.

### Before: the wrong order

VRRP was added to GW-R1 only, while GW-R2 still ran HSRP. Both routers now claimed `192.168.1.1`.

<p align="center">
  <img src="images/16-vrrp-mistake-gw-r1-master.png" alt="GW-R1 VRRP master while GW-R2 still runs HSRP" width="95%">
</p>
<p align="center"><em>Figure 16 · GW-R1 is VRRP <code>Master</code> for <code>192.168.1.1</code> with priority 110.</em></p>

<p align="center">
  <img src="images/17-vrrp-mistake-gw-r2-dupaddr.png" alt="GW-R2 HSRP active with duplicate address warning" width="95%">
</p>
<p align="center"><em>Figure 17 · At the same time GW-R2 is still HSRP <code>Active</code> for the same address, and its log has <code>%IP-4-DUPADDR</code> for <code>192.168.1.1</code> sourced by <code>0000.5e00.0101</code>, the VRRP virtual MAC.</em></p>

### After: remove the old protocol from both, then add the new one

```text
! GW-R1                                ! GW-R2
interface GigabitEthernet0/0           interface GigabitEthernet0/0
 no vrrp 1 ip 192.168.1.1               no standby 1
exit                                   exit
clear logging                          clear logging

! then, on both routers
! GW-R1                                ! GW-R2
interface GigabitEthernet0/0           interface GigabitEthernet0/0
 vrrp 1 ip 192.168.1.1                  vrrp 1 ip 192.168.1.1
 vrrp 1 priority 110                    vrrp 1 track 1 decrement 20
 vrrp 1 track 1 decrement 20
```

<p align="center">
  <img src="images/18-vrrp-clean-gw-r1-master.png" alt="GW-R1 VRRP master after clean migration" width="95%">
</p>
<p align="center"><em>Figure 18 · GW-R1 is <code>Master</code> with priority 110 and preempt (<code>Y</code>). The duplicate address check prints nothing.</em></p>

<p align="center">
  <img src="images/19-vrrp-clean-gw-r2-backup.png" alt="GW-R2 VRRP backup after clean migration" width="95%">
</p>
<p align="center"><em>Figure 19 · GW-R2 is <code>Backup</code> with priority 100 and sees <code>192.168.1.2</code> as Master. Its duplicate address check, run twice, also prints nothing.</em></p>

<p align="center">
  <img src="images/20-vrrp-pc-virtual-mac.png" alt="PC-A pings and ARP table showing the VRRP virtual MAC" width="95%">
</p>
<p align="center"><em>Figure 20 · PC-A still reaches <code>8.8.8.8</code>, and its ARP table now maps <code>192.168.1.1</code> to <code>00-00-5e-00-01-01</code>, the VRRP virtual MAC.</em></p>

> **The idea to remember.** Never run two redundancy protocols on the same virtual IP. Remove the old one from both routers first, then add the new one to both.

---

## 📈 07 · VRRP failure tests and comparison

![Section](https://img.shields.io/badge/Failover%20Timing%20%C2%B7%20Tracking%20%C2%B7%20Comparison-1F6FEB?style=for-the-badge)

**What it is.** The same uplink and hard failure tests were repeated on VRRP, with the same continuous ping.

<p align="center">
  <img src="images/21-vrrp-tracking-priority-90.png" alt="VRRP tracking lowers priority to 90" width="95%">
</p>
<p align="center"><em>Figure 21 · After GW-R1's uplink was shut down, the log shows the track object going <code>Up -> Down</code> and VRRP moving <code>Master -> Backup</code>. <code>show vrrp br</code> shows priority <b>90</b>, state <code>Backup</code> and master address <code>192.168.1.3</code>.</em></p>

<p align="center">
  <img src="images/22-vrrp-tracking-no-loss.png" alt="PC-A statistics during VRRP uplink failure" width="95%">
</p>
<p align="center"><em>Figure 22 · During the VRRP uplink failure PC-A sent 96 packets and received 96.</em></p>

<p align="center">
  <img src="images/23-vrrp-hard-failure-3-lost.png" alt="PC-A statistics for VRRP hard failure" width="95%">
</p>
<p align="center"><em>Figure 23 · VRRP hard failure: 141 packets sent, 138 received, <b>3 lost</b>.</em></p>

### Results side by side

| Test | HSRP | VRRP | Evidence |
|---|---|---|---|
| Uplink fails, tracking hands over | 0 lost | 0 lost | Figures 13 and 22 |
| Hard failure, switch port cut (`-w 1000`) | **7 lost** | **3 lost** | Figures 15 and 23 |

VRRP recovered about twice as fast. This matches the timers. HSRP waits for a 10 second hold time (Figure 04). VRRP waits for its master-down timer, which is 3 seconds plus a small delay that depends on priority. The `Time` column proves it: **3570** for priority 110 (Figure 18), **3609** for priority 100 (Figure 19) and **3648** for priority 90 (Figure 21).

### When no gateway answers (tested with HSRP)

<p align="center">
  <img src="images/24-no-gateway-answering.png" alt="PC-A pings with both gateways down" width="95%">
</p>
<p align="center"><em>Figure 24 · With the LAN interface shut down on both gateways, the pings to <code>192.168.1.1</code> and <code>8.8.8.8</code> return <code>Destination host unreachable</code> from <code>192.168.1.10</code>, which is PC-A itself. Windows still prints 0% loss for these replies.</em></p>

---

## 🧰 08 · Troubleshooting matrix

![Section](https://img.shields.io/badge/Symptoms%20%C2%B7%20Causes%20%C2%B7%20Evidence-57606A?style=for-the-badge)

| Symptom | Likely cause | How it was tested | Result | Evidence |
|---|---|---|---|---|
| Pings to the gateway return `Destination host unreachable` from the PC's own address | No device answers the virtual IP | LAN interface shut down on both gateways | Unreachable replies, and Windows shows 0% loss | Figure 24 |
| Packets lost although the standby gateway became Active | Internet-Sim sent replies to GW-R1 through its static route | Failed GW-R1's LAN link during a ping, then checked Internet-Sim | 21 of 54 lost. After PAT on both gateways, 0 of 51 lost | Figures 07, 08, 09, 10, 11 |
| `%IP-4-DUPADDR` for `192.168.1.1` | HSRP on one gateway and VRRP on the other claim the same virtual IP | VRRP on GW-R1 only, HSRP left on GW-R2 | Warning with the VRRP MAC on GW-R2 | Figures 16, 17 |
| Warning gone after migration | Old protocol removed from both before the new one was added | Logs cleared, clean migration, check repeated | No warnings, PC sees the VRRP MAC | Figures 18, 19, 20 |
| Active gateway keeps the role after its uplink dies | No tracking | Tracking added, uplink shut down | Priority drops from 110 to 90 and the other gateway takes over | Figures 12, 21 |
| Longer outage on a hard failure | No leave message, so the backup waits for its timer | Switch port to GW-R1 cut | HSRP lost 7 packets, VRRP lost 3 | Figures 15, 23 |

---

## 📝 09 · Design decisions and notes

![Section](https://img.shields.io/badge/Design%20Decisions%20%C2%B7%20Simulator%20Notes%20%C2%B7%20Improvements-0969DA?style=for-the-badge)

**Design decisions**

- **Why two uplinks and an Internet-Sim router.** A first hop protocol only matters if traffic can leave the LAN. Two uplinks let the tests show real traffic crossing whichever gateway is Active.
- **Why NAT on both gateways.** PAT keeps replies coming back to the gateway that sent the request, so Internet-Sim needs no knowledge of the LAN and failover does not depend on its routes.
- **Why priority 110 and 100 with preempt.** GW-R1 is the preferred gateway and takes the role back after a repair.
- **Why `decrement 20`.** 110 minus 20 is 90, which is below GW-R2's 100, so tracking always hands the role over.
- **Why the old protocol is removed from both routers first.** Two protocols on one virtual IP create a duplicate address, as Figures 16 and 17 show.
- **Why `ping -w 1000` for timing.** Each lost packet then counts as about one second, so the lost count is close to the outage time.

**Notes on the simulator**

- Windows prints `0% loss` when the replies are `Destination host unreachable`, because it counts any reply as received (Figure 24).
- `no vrrp 1` alone is rejected with `% Incomplete command`. The working command is `no vrrp 1 ip 192.168.1.1`, and it leaves `vrrp 1 priority` in the config.
- In the deliberate mistake only GW-R2 logged `%IP-4-DUPADDR`. An earlier version of this lab on Cisco Modeling Labs logged it on both routers.
- A shutdown on the router's own interface is a polite failure. The hard failure test cuts the switch port instead.
- The routers have no time source, so log timestamps show order only and should not be compared to the second.

**What I would improve**

- NAT state is not shared between the gateways. A ping recovers, but a long TCP session would reset after a failover.
- Add authentication to HSRP and VRRP, and tune the timers for sub-second failover.
- Track an upstream test address instead of the link state, so a failure beyond the next hop is also detected.

---

## 📂 Repository structure

```text
enterprise-gateway-redundancy-hsrp-vrrp-nat/
├── README.md
├── configs/
│   ├── core-switch.txt
│   ├── gw-r2.txt
│   ├── gw-r2.txt
│   ├── internet-sim.txt
│   └── pcs.md
└── images/
    ├── 01-topology.png
    ├── 02-base-network-gw-r1.png
    ├── 03-pc-addressing.png
    ├── 04-hsrp-gw-r1-active.png
    ├── 05-hsrp-gw-r2-standby.png
    ├── 06-hsrp-pc-virtual-mac.png
    ├── 07-return-route-cause.png
    ├── 08-packet-loss-before-nat.png
    ├── 09-nat-translation-gw-r1.png
    ├── 10-internet-sim-no-static-routes.png
    ├── 11-hsrp-lan-failover.png
    ├── 12-hsrp-tracking-priority-90.png
    ├── 13-hsrp-tracking-no-loss.png
    ├── 14-hsrp-hard-failure-nat-gw-r2.png
    ├── 15-hsrp-hard-failure-7-lost.png
    ├── 16-vrrp-mistake-gw-r1-master.png
    ├── 17-vrrp-mistake-gw-r2-dupaddr.png
    ├── 18-vrrp-clean-gw-r1-master.png
    ├── 19-vrrp-clean-gw-r2-backup.png
    ├── 20-vrrp-pc-virtual-mac.png
    ├── 21-vrrp-tracking-priority-90.png
    ├── 22-vrrp-tracking-no-loss.png
    ├── 23-vrrp-hard-failure-3-lost.png
    └── 24-no-gateway-answering.png
```

---

<div align="center">

Built and documented by [@mlungisi707](https://github.com/mlungisi707)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%" alt="footer banner"/>

</div>
