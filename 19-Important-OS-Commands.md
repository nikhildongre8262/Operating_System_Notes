
# Important Operating System Commands

## 1. Linux Commands

### System Information

| Command | Purpose |
|---|---|
| uname -a | Kernel and system information |
| hostname | Display hostname |
| whoami | Current username |
| uptime | System uptime |
| date | Display date and time |

### File Management

| Command | Purpose |
|---|---|
| pwd | Current directory |
| ls -la | List files |
| cd | Change directory |
| mkdir | Create directory |
| touch | Create empty file |
| cp | Copy files |
| mv | Move or rename files |
| rm | Remove files |

### Process Management

| Command | Purpose |
|---|---|
| ps aux | List processes |
| top | Monitor processes |
| pgrep | Search processes |
| kill PID | Send signal to process |
| jobs | List shell jobs |

### Memory and Disk

| Command | Purpose |
|---|---|
| free -h | Memory usage |
| df -h | Disk space |
| du -sh | Directory size |
| lsblk | List block devices |

### Networking

| Command | Purpose |
|---|---|
| ip addr | Network interfaces |
| ip route | Routing table |
| ping | Test connectivity |
| ss -tulnp | Listening sockets |
| nslookup | DNS lookup |
| traceroute | Trace network path |

### Logs

| Command | Purpose |
|---|---|
| journalctl | View systemd journal |
| dmesg | Kernel messages |
| last | Login history |

## 2. Windows Commands

### System Information

| Command | Purpose |
|---|---|
| systeminfo | System information |
| hostname | Computer name |
| whoami | Current user |
| ver | Windows version |

### Process Management

| Command | Purpose |
|---|---|
| tasklist | List processes |
| taskkill | Terminate process |
| taskmgr | Open Task Manager |

### Networking

| Command | Purpose |
|---|---|
| ipconfig | IP configuration |
| ipconfig /all | Detailed network information |
| ping | Connectivity test |
| tracert | Trace route |
| nslookup | DNS lookup |
| netstat -ano | Network connections and PIDs |
| arp -a | ARP cache |

### Troubleshooting

| Command | Purpose |
|---|---|
| sfc /scannow | Check protected system files |
| chkdsk | Check file system and disk |
| taskmgr | Open Task Manager |
| eventvwr.msc | Open Event Viewer |
| services.msc | Open Services |

## 3. Practical Exercise

Run these commands and record the results:

### Linux
1. uname -a
2. whoami
3. free -h
4. df -h
5. ps aux
6. ip addr
7. ss -tulnp

### Windows
1. systeminfo
2. whoami
3. tasklist
4. ipconfig /all
5. netstat -ano
6. hostname

## Key Takeaway

Knowing OS commands is essential for system administration and troubleshooting.
