
# Linux Fundamentals

## 1. What is Linux?

Linux is an open-source, Unix-like operating system kernel.

Linux distributions combine the Linux kernel with system utilities, libraries, and applications.

Examples:
- Ubuntu
- Debian
- Fedora
- Kali Linux
- Red Hat Enterprise Linux

## 2. Linux Architecture

Main components:

1. Hardware
2. Kernel
3. System Libraries
4. Shell
5. User Applications

## 3. Important Linux Directories

| Directory | Purpose |
|---|---|
| / | Root directory |
| /home | User directories |
| /root | Root user's home |
| /etc | Configuration files |
| /var | Variable data and logs |
| /tmp | Temporary files |
| /bin | Essential commands |
| /usr | User applications and data |
| /proc | Process and kernel information |
| /dev | Device files |

## 4. Linux File Permissions

Three permission types:

- r = Read
- w = Write
- x = Execute

Example:

chmod 755 file.sh

## 5. Important Linux Commands

### System Information
uname -a
hostname
uptime
whoami

### File Management
pwd
ls -la
cd
mkdir
touch
cp
mv
rm

### Process Management
ps aux
top
kill PID
pgrep process_name

### Memory and Disk
free -h
df -h
du -sh

### Networking
ip addr
ip route
ping
ss -tulnp
nslookup

## 6. Root and Sudo

Root is the superuser account with extensive system privileges.

sudo allows an authorized user to execute commands with elevated privileges.

## 7. Interview Questions

1. What is Linux?
2. What is a Linux distribution?
3. What is the root user?
4. What is sudo?
5. What is the /etc directory?
6. How do you check running processes?
7. How do you check IP configuration?
8. What is chmod?

## Key Takeaway

Linux knowledge is important for system administration, networking, cloud computing, and cybersecurity.
