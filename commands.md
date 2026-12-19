# Linux Command Reference

## 1. System Information

| Command | Description |
|---|---|
| `whoami` | Displays the current user |
| `hostname` | Displays the system hostname |
| `uname -a` | Displays kernel information |
| `cat /etc/os-release` | Displays operating system information |
| `pwd` | Displays the current directory |

## 2. File and Directory Management

| Command | Description |
|---|---|
| `mkdir` | Creates a directory |
| `cd` | Changes the current directory |
| `touch` | Creates an empty file |
| `ls -la` | Lists files and permissions |
| `echo` | Outputs text |
| `cp` | Copies files |
| `mv` | Moves or renames files |
| `cat` | Displays file contents |

## 3. File Permissions

| Command | Description |
|---|---|
| `chmod 600 confidential.txt` | Restricts read and write access to the owner |
| `chmod 644 confidential.txt` | Allows the owner to read and write, while others can read |
| `chmod 640 confidential.txt` | Allows owner read/write and group read access |
| `ls -l` | Displays detailed file permissions |

## 4. User and Privilege Management

| Command | Description |
|---|---|
| `whoami` | Identifies the current user |
| `id` | Displays user and group IDs |
| `groups` | Lists group memberships |
| `getent passwd "$USER"` | Displays user account information |
| `sudo -l` | Displays permitted administrative privileges |

## 5. Process Monitoring

| Command | Description |
|---|---|
| `ps aux` | Lists running processes |
| `top` | Monitors processes in real time |
| `free -h` | Displays memory usage |
| `df -h` | Displays disk usage |
| `uptime` | Displays system uptime |

## 6. Network Inspection

| Command | Description |
|---|---|
| `ip -br addr` | Displays network interfaces and IP addresses |
| `ip route` | Displays routing information |
| `ss -tuln` | Displays listening TCP and UDP ports |

## Key Takeaways

These Linux commands provide foundational skills for system administration, access control, security monitoring, network inspection, and cybersecurity operations.
