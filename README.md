# Secure Multi-Site Enterprise Network with FortiGate

**NSE 4 - FortiOS 7.6 Administrator | National Telecommunication Institute (NTI) | November 2026**

A secure two-site enterprise network built in EVE-NG. The headquarters (HQ) and the branch (BR) each sit behind their
own FortiGate firewall, reach the Internet through a shared ISP router, and are joined by a site-to-site IPsec VPN so
users at both sites can reach each other as if they were on one network.

## Contents

- [Topology](#topology)
- [Requirements coverage](#requirements-coverage)
- [Addressing plan](#addressing-plan)
- [What was implemented](#what-was-implemented)
- [Verification](#verification)
- [Evidence](#evidence)
- [Repository structure](#repository-structure)
- [How to reproduce the lab](#how-to-reproduce-the-lab)
- [Known limitations](#known-limitations)
- [Security note](#security-note)
- [Team](#team)

## Topology

![EVE-NG topology](images/topology-eve-ng.png)

Each FortiGate has three links: `port1` to the ISP router (WAN), `port2` to its LAN PC, and `port3` to the Net cloud
used for management and updates. The ISP router connects both sites to the Internet.

![Logical topology](images/topology-logical.png)

| Device | Hostname | Role |
|---|---|---|
| Headquarters firewall | `FGT-HQ` | HQ gateway: NAT, firewall policy, DHCP/DNS, user authentication, security profiles, VPN endpoint |
| Branch firewall | `FGT-BR` | Branch gateway with the same services and the other end of the VPN |
| ISP router (Cisco c7200) | `R1-ISP` | WAN transit between the sites and the Internet, PAT toward the Internet |
| HQ / Branch PCs (Windows) | `PC-HQ`, `PC-BR` | DHCP clients used to test login, filtering and cross-site connectivity |

## Requirements coverage

| # | Requirement | Implementation |
|---|---|---|
| - | Topology: 2 FortiGates, WAN connection, 2 end devices | 2 x FortiGate-VM, R1-ISP as the WAN, PC-HQ and PC-BR |
| 1 | Account configuration | 2 custom admin profiles (read-only, network operator) and 2 extra administrators with trusted hosts |
| 2 | Interface configuration | WAN static /30, LAN static /24 with DHCP and DNS, management port (DHCP) |
| 3 | Firewall policy | 3 policies: `LAN-to-WAN` (NAT), `LAN-to-VPN`, `VPN-to-LAN` |
| 4 | Routing | Static default route, VPN route, blackhole route (distance 254) |
| 5 | Authentication | Local user and group, active (captive-portal) login on the Internet policy |
| 6 | Two security profiles | Web Filter (static URL filter) and Antivirus, with SSL certificate inspection |
| 7 | VPN | Route-based IPsec IKEv2 site-to-site tunnel between HQ and BR |

## Addressing plan

| Segment | Network | Addresses |
|---|---|---|
| HQ LAN | `10.1.1.0/24` | `FGT-HQ` port2 = `.1`, DHCP pool `.100` - `.200` |
| Branch LAN | `10.2.2.0/24` | `FGT-BR` port2 = `.1`, DHCP pool `.100` - `.200` |
| HQ WAN link | `100.64.1.0/30` | `R1-ISP` fa1/0 = `.1`, `FGT-HQ` port1 = `.2` |
| Branch WAN link | `100.64.2.0/30` | `R1-ISP` fa2/0 = `.1`, `FGT-BR` port1 = `.2` |
| Internet / management | `192.168.139.0/24` (DHCP) | `R1-ISP` fa0/0 and each FortiGate `port3` (VMware NAT) |

## What was implemented

1. **Accounts** - `ReadOnlyProf` can only read; `NetOpsProf` can read and write network, firewall, VPN and security
   profiles but has read-only system access. `netadmin` and `opsadmin` use these profiles and are restricted to the
   site LAN and the management network (trusted hosts).
2. **Interfaces** - `port1` WAN, `port2` LAN, `port3` management. The FortiGate is the DHCP and DNS server of its LAN
   (the factory DHCP entry uses `vci-match`, so it is deleted and replaced), so DNS works before users log in.
3. **Firewall policies** - one Internet policy with source NAT, user group, SSL certificate inspection and the security
   profiles, plus one policy per VPN direction. Everything else is dropped by the implicit deny.
4. **Routing** - default route to the ISP, a route to the remote LAN through the tunnel, and a blackhole route with a
   higher distance (254) that only becomes active when the tunnel is down, so traffic never leaks to the Internet.
5. **Authentication** - local user `user1` in group `LAN-Users`. An unauthenticated user is redirected to a login page
   before browsing; the VPN policies carry no group, so inter-site traffic is never interrupted.
6. **Security profiles** - Web Filter with a static URL filter for `facebook.com` and `*.facebook.com`
   (FortiGuard category filtering disabled), and an Antivirus profile for HTTP, FTP, SMTP, POP3 and IMAP.
7. **VPN** - IKEv2 with a pre-shared key, `des-md5` / `des-sha1` proposals (the evaluation license allows low
   encryption only), DH group 14, DPD on-idle, auto-negotiate, and phase 2 selectors limited to the two LAN subnets.

## Verification

| Check | Where | What to expect |
|---|---|---|
| DHCP and DNS | `ipconfig /all` on a PC | IP `10.x.x.100`, gateway and DNS = the FortiGate |
| Authentication | Open a website from a PC | **Authentication Required** page; after login, Dashboard > Firewall Users shows `user1` |
| Policies | Policy & Objects > Firewall Policy, Log & Report > Forward Traffic | 3 policies and their sessions |
| Routing | `get router info routing-table all` | Default, tunnel and blackhole routes |
| VPN | `get vpn ipsec tunnel summary` | `selectors(total,up): 1/1` |
| Cross-site traffic | `ping 10.2.2.100` from `PC-HQ` | 4 of 4 replies through the tunnel |
| Read-only account | Log in as `netadmin` | Configuration cannot be changed |

## Evidence

| | |
|---|---|
| ![IPsec tunnel status](images/screenshots/07-ipsec-tunnel-status-hq.png) | ![Cross-site ping](images/screenshots/07-cross-site-ping.png) |
| IPsec tunnel is up (HQ) | HQ PC pings the branch PC through the tunnel |
| ![Authentication prompt](images/screenshots/05-authentication-prompt.png) | ![Authenticated users](images/screenshots/05-authenticated-users.png) |
| Login page for an unauthenticated user | `user1` authenticated from `10.1.1.100` |
| ![Firewall policies](images/screenshots/03-firewall-policy-list.png) | ![Routing monitor](images/screenshots/04-routing-monitor.png) |
| The three firewall policies | Routing monitor |

All screenshots are in [`images/screenshots`](images/screenshots), numbered by requirement.

## Repository structure

```text
.
|-- README.md
|-- configs/
|   |-- FGT-HQ.conf        FortiGate HQ full configuration (passwords are placeholders)
|   |-- FGT-BR.conf        FortiGate Branch full configuration (passwords are placeholders)
|   `-- R1-ISP.cfg         ISP router configuration (passwords are placeholders)
|-- docs/
|   |-- FortiGate_Project_Documentation.pdf    Full project documentation (49 pages)
|   |-- FortiGate_Project_Documentation.docx   Editable version
|   `-- FortiGate_Project_Presentation.pdf     Short presentation of the project
`-- images/
    |-- topology-eve-ng.png
    |-- topology-logical.png
    `-- screenshots/       Evidence, numbered by requirement
```

## How to reproduce the lab

**Requirements:** EVE-NG with FortiGate-VM64-KVM 7.6.8, a Cisco c7200 (Dynamips) router with `fa0/0`, `fa1/0`, `fa2/0`,
two Windows PCs, and two NAT clouds (VMware NAT, `192.168.139.0/24`).

1. Build the topology: `FGT-HQ port1` to `R1-ISP fa1/0`, `FGT-BR port1` to `R1-ISP fa2/0`, `port2` of each FortiGate to
   its PC, `port3` of each FortiGate and `R1-ISP fa0/0` to the NAT clouds.
2. FortiGate nodes: **1 CPU and 2048 MB RAM** (more makes the evaluation license invalid), console `telnet`.
3. Configure `R1-ISP` with [`configs/R1-ISP.cfg`](configs/R1-ISP.cfg) after replacing the `<PASSWORD>` placeholders.
4. On each FortiGate: `execute factoryreset`, log in as `admin` with an empty password and set a new one, then
   activate the **evaluation license** (System > FortiGate VM License; one trial per FortiCare account, so each
   FortiGate needs its own account).
5. Paste [`configs/FGT-HQ.conf`](configs/FGT-HQ.conf) or [`configs/FGT-BR.conf`](configs/FGT-BR.conf) in chunks and
   replace `<PASSWORD>` and `<PRE-SHARED-KEY>`. Type the administrators block by hand: FortiOS asks for the current
   admin password while creating administrators.
6. Set the PCs to obtain an IP address automatically and run the checks in [Verification](#verification).

## Known limitations

- **Evaluation license:** at most 3 interfaces, 3 firewall policies and 3 static routes, 1 CPU and 2 GB RAM, and low
  encryption only (hence the DES proposals). The design stays inside these limits.
- **Security profiles:** the Web Filter and Antivirus profiles are configured and attached to the Internet policy, but in
  our lab the evaluation license has no FortiGuard subscription and the test pages (`facebook.com`, the EICAR file)
  still loaded. Blocking was therefore not demonstrated.
- HTTPS malware scanning would need deep SSL inspection with the FortiGate CA installed on the clients.

## Security note

All passwords and the VPN pre-shared key in this repository are placeholders. Replace them with unique, strong values
before any real use. The DES VPN proposals exist only because of the evaluation license; use AES-256 with SHA-256 and a
larger DH group once the license allows it.

## Team

- Mahmoud Ayman Elgendy
- Abdelrahman Ashraf Barakat
- Mohamed Khaled Soliman
- Alsaieed Ashraf Alsaieed

*NSE 4 - FortiOS 7.6 Administrator course project, NTI, November 2026.*
