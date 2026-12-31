### Nmap Tutorial – Beginner to Advanced

Nmap (Network Mapper) is a network scanning and reconnaissance tool used by cybersecurity professionals, penetration testers and system administrators.

Since you're learning HTB, Metasploitable 2 and Kali/Parrot tools, we'll use Nmap for practical lab-based penetration testing.

![Network Scanning by Nmap. Nmap is a powerful network security… | by Auntor Acharja | Medium](https://images.openai.com/static-rsc-4/2CpfyQYbxD-WJLJze5_B2J3PWrc3R1BojwgmUVV4WtuQmclD6YMYL-991VaPZUOwHCA4zsnZhFZ9kBOm5cbOGa8EZjSJ0KrDONZhEgrNFNNDXn3YWmOlEmcxmTZqAz4vPwFmwWfBzMkdSh-GfV-K5ZV4Y9WzAN6zvzb1zxgsNBS72O-Jd9LqB6KaDy0a9atS?purpose=fullsize)

### 1\. What can Nmap do?

| Feature           | Purpose                        |
| ----------------- | ------------------------------ |
| Host discovery    | Find active devices            |
| Port scanning     | Find open ports                |
| Service detection | Identify SSH, HTTP, FTP etc.   |
| Version detection | Find software versions         |
| OS detection      | Estimate operating system      |
| Script scanning   | Find potential vulnerabilities |
| Network mapping   | Discover network devices       |

### 2\. Install Nmap

On Fedora:

```bash
sudo dnf install nmap -y
```

On Kali / Parrot:

```bash
sudo apt update
sudo apt install nmap -y
```

Check version:

```bash
nmap --version
```

### 3\. Basic scanning

Scan a single machine:

```bash
nmap 192.168.1.10
```

Scan multiple IP addresses:

```bash
nmap 192.168.1.10 192.168.1.20
```

Scan an IP range:

```bash
nmap 192.168.1.1-100
```

Scan an entire subnet:

```bash
nmap 192.168.1.0/24
```

### 4\. Host discovery

Find which devices are active without performing a port scan.

```bash
nmap -sn 192.168.1.0/24
```

Useful options:

| Command | Meaning                                     |
| ------- | ------------------------------------------- |
| -sn     | Host discovery only                         |
| -Pn     | Skip host discovery; treat target as online |
| -n      | Disable DNS resolution                      |
| -R      | Always resolve DNS                          |

### 5\. Port scanning

![Wie nmap offene Ports erkennt - mialikescoffee.com](https://images.openai.com/static-rsc-4/SN_rw_YgDdzM12iIqMMZ65LvCc4QNFGlmZGvez8AHran9qWX92Q7nMnMA5UhV1pZsV3RkEPBjyISbVjHtxAT3FXjclpDNWgYz91rr5eB0qz6rsm_1Lq5PxLNXfRlPdKCnS8sPIiS-w3yP-AAl9ETg3LJKg6vkd4UXnxynYJke5VcrJp7csWsfWaZ2ZKrjl4-?purpose=fullsize)

Scan default popular ports:

```bash
nmap 192.168.1.10
```

Scan specific ports:

```bash
nmap -p 22,80,443 192.168.1.10
```

Scan a port range:

```bash
nmap -p 1-1000 192.168.1.10
```

Scan all TCP ports:

```bash
nmap -p- 192.168.1.10
```

Fast scan:

```bash
nmap -F 192.168.1.10
```

TCP SYN scan:

```bash
sudo nmap -sS 192.168.1.10
```

TCP connect scan:

```bash
nmap -sT 192.168.1.10
```

### 6\. Service and version detection

Find out what software is running on open ports.

```bash
nmap -sV 192.168.1.10
```

Example output:

```text
PORT    STATE SERVICE VERSION
22/tcp  open  ssh     OpenSSH
80/tcp  open  http    Apache
3306/tcp open mysql   MySQL
```

This information helps you decide which services need further investigation.

### 7\. OS detection

```bash
sudo nmap -O 192.168.1.10
```

Combined service and OS detection:

```bash
sudo nmap -sV -O 192.168.1.10
```

### 8\. Nmap aggressive scan

```bash
sudo nmap -A 192.168.1.10
```

`-A` enables:

* OS detection

* Version detection

* Default NSE scripts

* Traceroute

It can be useful during lab reconnaissance, but produces more traffic.

### 9\. Nmap scripting engine (NSE)

NSE is one of Nmap's most powerful features. It allows you to run scripts for service enumeration, configuration checks and vulnerability detection.

List available scripts:

```bash
ls /usr/share/nmap/scripts/
```

Search for scripts:

```bash
ls /usr/share/nmap/scripts/ | grep ssh
```

### Useful NSE commands

| Command                   | Purpose                             |
| ------------------------- | ----------------------------------- |
| -sC                       | Run default scripts                 |
| --script=ssh-auth-methods | Check SSH authentication methods    |
| --script=http-title       | Retrieve HTTP page title            |
| --script=ftp-anon         | Check anonymous FTP access          |
| --script=smb-os-discovery | Enumerate SMB information           |
| --script=vuln             | Run vulnerability detection scripts |

Examples:

HTTP enumeration:

```bash
nmap -p 80 --script=http-title 192.168.1.10
```

FTP enumeration:

```bash
nmap -p 21 --script=ftp-anon 192.168.1.10
```

SSH enumeration:

```bash
nmap -p 22 --script=ssh-auth-methods 192.168.1.10
```

Default script scan:

```bash
nmap -sC 192.168.1.10
```

Only run scripts against systems you own or have permission to test. Some NSE scripts can be intrusive.

### 10\. Timing and performance

Nmap provides six timing templates.

| Option | Speed           |
| ------ | --------------- |
| -T0    | Extremely slow  |
| -T1    | Very slow       |
| -T2    | Slow            |
| -T3    | Normal          |
| -T4    | Fast            |
| -T5    | Very aggressive |

Example:

```bash
nmap -T4 192.168.1.10
```

For your local HTB-style lab, `-T4` is a reasonable starting point.

### 11\. Save scan results

Save normal output:

```bash
nmap -oN scan.txt 192.168.1.10
```

Save XML:

```bash
nmap -oX scan.xml 192.168.1.10
```

Save all major formats:

```bash
nmap -oA metasploitable-scan 192.168.1.10
```

This creates:

* `metasploitable-scan.nmap`

* `metasploitable-scan.xml`

* `metasploitable-scan.gnmap`

### 12\. Important Nmap options cheat sheet

| Option | Description         |
| ------ | ------------------- |
| -p-    | All TCP ports       |
| -p 80  | Specific port       |
| -sS    | SYN scan            |
| -sT    | TCP connect scan    |
| -sU    | UDP scan            |
| -sV    | Version detection   |
| -O     | OS detection        |
| -A     | Aggressive scan     |
| -sC    | Default scripts     |
| -Pn    | Skip host discovery |
| -sn    | Host discovery only |
| -T4    | Faster timing       |
| -v     | Verbose output      |
| -oN    | Save normal output  |

### 13\. Practical lab: Scan Metasploitable 2

Hands-on practice

![How To install Metasploitable - Zero-Day Snoop](https://images.openai.com/static-rsc-4/fL43pzAWx_Uja-CmOYPLx2hDsXc6ryRGxNnTD4HSliRbvFMxhtdPEqya-amz8T49kSzXjFa-L1JkmhNniClTfApwRpNPgpB0QW3z11YH8-MDPEvfn7JdxfdidYLXs_PJugWUWr3TpECDlE15c7zTmn-fUKJWOeKVpq8beKich4TXN2890kXYc-3UO9ghz3t7?purpose=fullsize)

You already have a Metasploitable 2 Docker lab. Let's use it as the target.

Step 1: Find the target IP

From your Kali container:

```bash
ip route
```

Check your Docker network:

```bash
docker network ls
```

From the Fedora host, inspect the target container:

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' metasploitable2
```

Step 2: Discover active target

Replace the IP with the actual address:

```bash
nmap -sn TARGET_IP
```

Step 3: Scan all TCP ports

```bash
nmap -p- -T4 TARGET_IP
```

Step 4: Detect service versions

```bash
nmap -sV -p PORTS TARGET_IP
```

Replace `PORTS` with the open ports discovered in step 3.

Step 5: Enumerate services

```bash
nmap -sC -sV TARGET_IP
```

Step 6: Check potential vulnerabilities

```bash
nmap --script vuln TARGET_IP
```

Review the findings manually. A script result is not proof that a system is exploitable.

### 14\. Understanding Nmap port states

You will encounter these states during scanning:

| State | Meaning | |---|---| | `open` | Application is accepting connections | | `closed` | Port is reachable but no application is listening | | `filtered` | Firewall or network filtering prevents determination | | `unfiltered` | Port is accessible but open/closed cannot be determined | | `open|filtered` | Nmap cannot distinguish between open and filtered | | `closed|filtered` | Nmap cannot distinguish between closed and filtered |

