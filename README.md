# Linux Networking Configuration and Troubleshooting

## Project Overview

This practical exercise covers basic Linux network administration and troubleshooting using Ubuntu Server running in VirtualBox with Vagrant.

The exercises include static IP configuration, network connectivity testing, packet capture, firewall configuration, and DNS troubleshooting.

## Environment

- **Operating System:** Ubuntu Server 22.04
- **Virtualization:** VirtualBox
- **Management:** Vagrant
- **Network Manager:** Netplan
- **Network Renderer:** systemd-networkd

### Network Interfaces

| Interface | Network Type | IP Address |
|---|---|---|
| enp0s3 | VirtualBox NAT | 10.0.2.15/24 |
| enp0s8 | Host-only | 192.168.56.10/24 |
| lo | Loopback | 127.0.0.1 |

## Task 1: Configure a Static IP Address

### Objective

Configure a static IP address on the host-only network interface using Netplan.

### Configuration

File: `/etc/netplan/50-vagrant.yaml`

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
        - 192.168.56.10/24
```

### Apply Configuration

```bash
sudo chmod 600 /etc/netplan/50-vagrant.yaml
sudo netplan generate
sudo netplan apply
```

### Verify Configuration

```bash
ip -br addr
```

Expected result:

```text
enp0s3  UP  10.0.2.15/24
enp0s8  UP  192.168.56.10/24
```

**Result:** Static IP configuration successful.

## Task 2: Test Network Connectivity

### Objective

Verify connectivity between the Ubuntu server, its gateway, and the internet.

### Test 1: Test the VirtualBox NAT Gateway

```bash
ping -c 4 10.0.2.2
```

Result:

- 4 packets transmitted
- 4 packets received
- 0% packet loss
- Average response time: 0.637 ms

### Test 2: Test Internet Connectivity

```bash
ping -c 4 google.com
```

Result:

- 4 packets transmitted
- 4 packets received
- 0% packet loss
- Average response time: 34.780 ms

**Result:** Gateway connectivity, DNS resolution, and internet connectivity successful.

![Screenshot-1](Screenshot-1.png)

## Task 3: Capture Network Traffic Using tcpdump

### Objective

Capture and inspect network packets using tcpdump.

### Install tcpdump

```bash
sudo apt update
sudo apt install tcpdump -y
```

### Start Packet Capture

```bash
sudo tcpdump -i enp0s3 -w capture.pcap
```

### Generate Network Traffic

Open another terminal and execute:

```bash
ping -c 5 google.com
```

### Stop Packet Capture

Press `CTRL + C`.

### Read the Captured Packets

```bash
sudo tcpdump -r capture.pcap
```

### Packet Analysis

The capture showed:

- ICMP echo requests sent from Ubuntu to Google's server.
- ICMP echo replies received from Google's server.
- TCP traffic associated with SSH communication.

**Result:** Network traffic successfully captured and inspected.

## Task 4: Configure the UFW Firewall

### Objective

Configure Ubuntu's firewall to allow SSH, HTTP, and HTTPS traffic.

### Check Firewall Status

```bash
sudo ufw status
```

Initial result:

```text
Status: inactive
```

### Configure Firewall Rules

Allow SSH:

```bash
sudo ufw allow ssh
```

Allow HTTP:

```bash
sudo ufw allow http
```

Allow HTTPS:

```bash
sudo ufw allow https
```

### Enable Firewall

```bash
sudo ufw enable
```

### Verify Firewall Configuration

```bash
sudo ufw status verbose
```

Final result:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)

To       Action    From
--       ------    ----
22/tcp   ALLOW IN  Anywhere
80/tcp   ALLOW IN  Anywhere
443      ALLOW IN  Anywhere
```

IPv6 rules were also configured.

**Result:** UFW successfully enabled with SSH, HTTP, and HTTPS allowed.

![Screenshot-2](Screenshot-2.png)

## Task 5: Troubleshoot DNS Using dig

### Objective

Use the `dig` command to troubleshoot DNS resolution and verify domain name lookups.

### Install DNS Utilities

```bash
sudo apt update
sudo apt install dnsutils -y
```

### Test 1: Query the Default DNS Resolver

```bash
dig google.com
```

Important output:

```text
status: NOERROR
```

Answer section:

```text
google.com. IN A 142.250.140.100
google.com. IN A 142.250.140.102
google.com. IN A 142.250.140.101
google.com. IN A 142.250.140.138
google.com. IN A 142.250.140.139
google.com. IN A 142.250.140.113
```

DNS server:

```text
SERVER: 127.0.0.53#53
```

Query time:

```text
47 msec
```

![Screenshot-3](Screenshot-3.png)

### Test 2: Query Google's Public DNS Server

```bash
dig @8.8.8.8 google.com
```

Important output:

```text
status: NOERROR
```

DNS server:

```text
SERVER: 8.8.8.8#53
```

Query time:

```text
47 msec
```

Six IPv4 addresses were returned successfully.

### DNS Analysis

- `NOERROR` indicates successful DNS resolution.
- `A` records contain IPv4 addresses.
- `127.0.0.53` is Ubuntu's local DNS stub resolver.
- `8.8.8.8` is Google's public DNS resolver.
- Query time measures how long the DNS response took.

**Result:** DNS resolution successfully tested using both the default resolver and Google's public DNS.

![Screenshot-4](Screenshot-4.png)

## Final Results

| Task | Description | Status |
|---|---|---|
| 1 | Static IP configuration using Netplan | Completed |
| 2 | Network connectivity testing using ping | Completed |
| 3 | Packet capture using tcpdump | Completed |
| 4 | Firewall configuration using UFW | Completed |
| 5 | DNS troubleshooting using dig | Completed |

## Skills Learned

Through this practical exercise, I gained experience with:

- Linux network interface configuration.
- Static IP addressing and subnet configuration.
- Netplan and systemd-networkd.
- Network connectivity troubleshooting.
- ICMP and ping testing.
- Packet capture and analysis using tcpdump.
- Firewall configuration using UFW.
- DNS resolution and troubleshooting using dig.
- Understanding IPv4 addresses, DNS records, and network traffic.

## Conclusion

This practical exercise provided hands-on experience with Linux networking and system administration.

I successfully configured a static IP address, tested network connectivity, captured and inspected network traffic, enabled the UFW firewall, and performed DNS troubleshooting.

All five networking tasks were completed successfully on Ubuntu Server.
