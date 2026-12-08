# Smart Campus Network

A Cisco Packet Tracer (8.2.2) design connecting three college blocks through one router.

## Topology
![Smart Campus Network topology diagram](topology.png)

| Block | Network | Gateway (CORE-R1) | Switch | Servers | PCs |
|---|---|---|---|---|---|
| Old Institute | 192.168.1.0/24 | 192.168.1.1 (G0/0) | OLD-SW | OLD-DHCP .254 | 4 |
| New Institute | 192.168.2.0/24 | 192.168.2.1 (G0/1) | NEW-SW | NEW-DNS .254 | 4 |
| SDC Building | 192.168.3.0/24 | 192.168.3.1 (G0/2) | SDC-SW | SDC-WEB .254, SDC-FTP .55 | 4 |

Devices: 1 Cisco 2911 router, 3 Cisco 2960 switches, 4 servers, 12 PCs.

## Services
- **DHCP:** central server, one pool per block (.100 to .199), relayed with `ip helper-address`
- **DNS:** `college.edu`, `GOKUL.com` (web), `ftp.college.edu` (FTP)
- **Web:** HTTP/HTTPS on SDC-WEB
- **FTP:** on SDC-FTP (default lab accounts, for simulation only)
- **Routing:** inter-block routing on CORE-R1 (directly connected; RIP is configured for future routers)

## How to test
1. Open `SmartCampus-Network.pkt` and wait for the links to turn green.
2. On each PC, check Desktop > IP Configuration shows an address in its block. If not, switch to Static, then back to DHCP.
3. From OLD-PC1: `ping 192.168.2.254`, then `ping college.edu`
4. Web Browser: `http://college.edu`
5. `ftp ftp.college.edu`

## Future enhancements (not yet implemented)
- VLANs for staff, students and servers
- ACLs to restrict student access to FTP
- SSH, passwords and switch port security
- Wi-Fi access points in each block
- A second router or link for redundancy
- Email and Syslog servers,
- by Gokul R ,kabbadi_gokul_007
