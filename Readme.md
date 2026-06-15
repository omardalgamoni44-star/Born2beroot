# Born2beRoot

created by  >> omar dalgamoni

---

## Description

Born2beRoot is a system administration project where you set up a secure Linux server inside a virtual machine. You configure the OS from scratch — no graphical interface — applying strict security policies covering disk encryption, firewall rules, SSH hardening, password policies, sudo configuration, and automated monitoring.

**Goal:** Understand how a real server is built and secured, making deliberate choices at every step.

---

## Project Description

### OS Choice: Debian vs Rocky Linux

| Feature | Debian | Rocky Linux |
|---|---|---|
| Target audience | General / beginners | Enterprise (RHEL clone) |
| Package manager | apt / dpkg | dnf / rpm |
| Security module | AppArmor | SELinux |
| Firewall tool | UFW | firewalld |
| Complexity | Lower — recommended for beginners | Higher — no KDump required but SELinux setup is complex |
| Stability | Very stable, large community | Enterprise-grade, long support cycle |
| Init system | systemd | systemd |

**Recommendation:** Debian is strongly recommended if this is your first time doing system administration.

### AppArmor vs SELinux

| | AppArmor | SELinux |
|---|---|---|
| Model | Path-based (profiles per application) | Label-based (every object gets a security context) |
| Ease of use | Easier to configure and debug | More powerful but steeper learning curve |
| Default on | Debian/Ubuntu | RHEL/Rocky/Fedora |
| Policy style | Whitelisting via profiles | Type enforcement / role-based access control |
| Tooling | `aa-status`, `aa-enforce`, `aa-complain` | `sestatus`, `semanage`, `audit2allow` |

### UFW vs firewalld

| | UFW | firewalld |
|---|---|---|
| Full name | Uncomplicated Firewall | firewalld |
| Backend | iptables / nftables | nftables (or iptables) |
| Default on | Debian/Ubuntu | RHEL/Rocky/Fedora |
| Concept | Simple rules on a single zone | Zone-based dynamic management |
| Ease of use | Simpler syntax for basic rules | More flexible for complex setups |

### VirtualBox vs UTM

| | VirtualBox | UTM |
|---|---|---|
| Platform | Windows, Linux, macOS (Intel) | macOS (Intel + Apple Silicon M1/M2) |
| Architecture emulation | x86/x86_64 | x86, ARM, and others via QEMU |
| Use case | Standard choice on most machines | Required on Apple Silicon Macs |
| Disk format | `.vdi` | `.qcow2` |
| Performance on M1 | Not supported | Good (native ARM) |

---

## Instructions

### Step 1 — Download Debian

1. Go to [https://www.debian.org/distrib/](https://www.debian.org/distrib/) and download the latest **stable** netinstall ISO (e.g. `debian-12.x.x-amd64-netinst.iso`).
2. Do **not** use testing or unstable branches.

---

### Step 2 — Create the Virtual Machine

**In VirtualBox:**

1. Open VirtualBox → click **New**.
2. Name: `yourlogin42` (e.g. `wil42`)
3. Type: **Linux**, Version: **Debian (64-bit)**
4. RAM: 1024 MB (minimum)
5. Hard disk: Create a new VDI, **Dynamically allocated**, at least 8 GB
6. Go to **Settings → Storage** → attach the Debian ISO to the optical drive.
7. Start the VM.

---

### Step 3 — Install Debian

At the boot menu, choose **Install** (not graphical install — you don't need a GUI).

Follow these steps through the installer:

1. **Language / Region / Keyboard** — choose your preferences.
2. **Hostname** — set it to `yourlogin42` (e.g. `wil42`).
3. **Domain name** — leave blank or enter anything.
4. **Root password** — set a strong password (must comply with the policy you'll configure later).
5. **New user** — create a user with your 42 login as the username. Set its password too.
6. **Partitioning** — choose **Manual** to set up encrypted LVM partitions.

#### Partitioning with Encrypted LVM

The subject requires at least 2 encrypted partitions using LVM. Here is a working layout:

```
sda (8 GB disk)
├── sda1   487M   /boot       (primary, ext2, not encrypted)
├── sda2   1K     extended
└── sda5   ~7.5G  encrypted LVM
    └── sda5_crypt  (LUKS container)
        ├── wil--vg-root   2.8G   /         (ext4)
        ├── wil--vg-swap   976M   [SWAP]
        └── wil--vg-home   3.8G   /home     (ext4)
```

**How to do it in the Debian installer:**

- Select the disk → **Manual** partitioning.
- Create `/boot` as a primary partition (~500MB, ext2).
- Create a second partition using the remaining space — do **not** assign a mount point yet.
- Go to **Configure encrypted volumes** → encrypt the second partition → set a passphrase.
- Go to **Configure the Logical Volume Manager**:
  - Create a volume group (e.g. `wil-vg`) on the encrypted partition.
  - Create logical volumes: `root` (~2.8G), `swap` (~1G), `home` (~3.8G).
- Assign mount points: `/` → root LV, `swap` → swap LV, `/home` → home LV.
- Finish partitioning and confirm writing changes.

7. **Software selection** — deselect everything except **SSH server** and **standard system utilities**. No desktop environment. No graphical server.
8. **GRUB** — install GRUB to the primary drive (`/dev/sda`).
9. Reboot into your new system. You will be prompted for the LUKS passphrase on every boot.

---

### Step 4 — First Login and Basic Setup

Log in as root or your user. Confirm you are in a terminal with no GUI.

Verify AppArmor is running:
```bash
/usr/sbin/aa-status
# or
systemctl status apparmor
```

---

### Step 5 — Install sudo

```bash
su -          # switch to root
apt update
apt install sudo
usermod -aG sudo yourlogin
```

Log out and back in for the group change to take effect. Verify:
```bash
groups yourlogin
# should include: yourlogin sudo
```

---

### Step 6 — Create the user42 Group and Add Your User

```bash
groupadd user42
usermod -aG user42 yourlogin
groups yourlogin
# should include: yourlogin sudo user42
```

---

### Step 7 — Configure SSH on Port 4242

Edit the SSH daemon config:
```bash
nano /etc/ssh/sshd_config
```

Find and set (or add) these lines:
```
Port 4242
PermitRootLogin no
```

Restart SSH:
```bash
systemctl restart ssh
```

Verify it is listening on port 4242:
```bash
ss -tunlp | grep 4242
```

---

### Step 8 — Configure UFW Firewall

```bash
apt install ufw
ufw default deny incoming
ufw default allow outgoing
ufw allow 4242/tcp
ufw enable
ufw status verbose
```

Only port 4242 should appear as allowed. The firewall must be active on startup — `ufw enable` handles this automatically.

---

### Step 9 — Strong Password Policy

#### Password Aging (login.defs)

Edit `/etc/login.defs`:
```bash
nano /etc/login.defs
```

Set:
```
PASS_MAX_DAYS   30
PASS_MIN_DAYS   2
PASS_WARN_AGE   7
```

These settings apply to **new** accounts. To apply to existing accounts (including root):
```bash
chage -M 30 -m 2 -W 7 yourlogin
chage -M 30 -m 2 -W 7 root
```

Verify:
```bash
chage -l yourlogin
chage -l root
```

#### Password Complexity (PAM)

Install the PAM quality module:
```bash
apt install libpam-pwquality
```

Edit `/etc/pam.d/common-password`. Find the line with `pam_pwquality.so` and set it to:
```
password requisite pam_pwquality.so retry=3 minlen=10 ucredit=-1 lcredit=-1 dcredit=-1 maxrepeat=3 usercheck=1 difok=7 enforce_for_root
```

**Parameter breakdown:**
- `minlen=10` — minimum 10 characters
- `ucredit=-1` — at least 1 uppercase letter
- `lcredit=-1` — at least 1 lowercase letter
- `dcredit=-1` — at least 1 digit
- `maxrepeat=3` — no more than 3 consecutive identical characters
- `usercheck=1` — password must not contain the username
- `difok=7` — at least 7 characters must differ from the previous password
- `enforce_for_root` — root must also comply (note: `difok` does not apply to root)

After configuring, change all existing passwords to enforce the new policy:
```bash
passwd yourlogin
passwd root
```

---

### Step 10 — Configure sudo (sudoers)

Create a dedicated sudoers drop-in file:
```bash
visudo -f /etc/sudoers.d/sudoconfig
```

Add the following:
```
Defaults        passwd_tries=3
Defaults        badpass_message="Wrong password. Access denied."
Defaults        logfile="/var/log/sudo/sudo.log"
Defaults        log_input
Defaults        log_output
Defaults        requiretty
Defaults        secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"
```

Create the log directory:
```bash
mkdir -p /var/log/sudo
```

**What each directive does:**
- `passwd_tries=3` — max 3 wrong password attempts
- `badpass_message` — custom error message on wrong password
- `log_input` / `log_output` — log all commands run with sudo (inputs and outputs)
- `logfile` — where the log is stored
- `requiretty` — sudo can only be run from a real terminal (TTY), not scripts
- `secure_path` — restricts the PATH available to sudo commands

---

### Step 11 — The monitoring.sh Script

Create the script:
```bash
nano /usr/local/bin/monitoring.sh
chmod +x /usr/local/bin/monitoring.sh
```

#### Full script:

```bash
#!/bin/bash

# --- Architecture and kernel ---
ARCH=$(uname -a)

# --- Physical CPUs ---
PCPU=$(grep -c "^physical id" /proc/cpuinfo 2>/dev/null)
[ -z "$PCPU" ] || [ "$PCPU" -eq 0 ] && PCPU=$(grep -c "^processor" /proc/cpuinfo)

# --- Virtual CPUs (logical processors) ---
VCPU=$(grep -c "^processor" /proc/cpuinfo)

# --- RAM usage ---
RAM_TOTAL=$(free -m | awk '/^Mem:/ {print $2}')
RAM_USED=$(free -m | awk '/^Mem:/ {print $3}')
RAM_PCT=$(free | awk '/^Mem:/ {printf "%.2f", $3/$2*100}')

# --- Disk usage ---
DISK_TOTAL=$(df -BG --total | tail -1 | awk '{print $2}')
DISK_USED=$(df -BM --total | tail -1 | awk '{print $3}')
DISK_PCT=$(df --total | tail -1 | awk '{printf "%d", $3/$2*100}')

# --- CPU load ---
CPU_LOAD=$(top -bn1 | grep "^%Cpu" | awk '{printf "%.1f", $2 + $4}')

# --- Last boot ---
LAST_BOOT=$(who -b | awk '{print $3, $4}')

# --- LVM active? ---
LVM_USE=$(if lsblk | grep -q "lvm"; then echo "yes"; else echo "no"; fi)

# --- Active TCP connections ---
TCP_CONN=$(ss -ta | grep ESTAB | wc -l)

# --- Logged-in users ---
USER_LOG=$(users | wc -w)

# --- IPv4 and MAC ---
IPV4=$(hostname -I | awk '{print $1}')
MAC=$(ip link | awk '/ether/ {print $2; exit}')

# --- Sudo command count ---
SUDO_COUNT=$(grep -c "COMMAND" /var/log/sudo/sudo.log 2>/dev/null || echo 0)

# --- Broadcast ---
wall "
#Architecture: $ARCH
#Physical CPU: $PCPU
#vCPU: $VCPU
#Memory Usage: $RAM_USED/${RAM_TOTAL}MB ($RAM_PCT%)
#Disk Usage: $DISK_USED/${DISK_TOTAL} ($DISK_PCT%)
#CPU load: $CPU_LOAD%
#Last boot: $LAST_BOOT
#LVM use: $LVM_USE
#TCP Connections: $TCP_CONN ESTABLISHED
#User log: $USER_LOG
#Network: IP $IPV4 ($MAC)
#Sudo: $SUDO_COUNT cmd"
```

#### How each section works:

| Line | Tool used | What it does |
|---|---|---|
| `uname -a` | uname | Prints full kernel/architecture info |
| `/proc/cpuinfo` | grep/awk | Counts physical and logical CPU entries |
| `free -m` | free | Shows RAM in MB; awk extracts total/used |
| `df -BG` | df | Shows disk usage in GB across all filesystems |
| `top -bn1` | top | One-shot CPU snapshot; awk sums user+system % |
| `who -b` | who | Shows last system boot time |
| `lsblk` | lsblk | Lists block devices; grep checks for lvm type |
| `ss -ta` | ss | Lists TCP sockets; grep ESTAB counts established |
| `users` | users | Lists logged-in users; wc -w counts them |
| `hostname -I` | hostname | Returns all IP addresses |
| `ip link` | ip | Lists network interfaces with MAC addresses |
| `/var/log/sudo/sudo.log` | grep | Counts lines containing COMMAND = one per sudo run |
| `wall` | wall | Broadcasts the message to all terminals |

---

### Step 12 — Schedule monitoring.sh with cron

Open root's crontab:
```bash
crontab -e
```

Add this line to run every 10 minutes from boot:
```
*/10 * * * * /usr/local/bin/monitoring.sh
```

To run at startup AND every 10 minutes:
```
@reboot /usr/local/bin/monitoring.sh
*/10 * * * * /usr/local/bin/monitoring.sh
```

**How to interrupt it without modifying the script (for the defense):**
```bash
crontab -e
# Comment out or remove the line — this stops the scheduling without touching the script itself
```
Or simply stop cron temporarily:
```bash
systemctl stop cron
```

---

### Step 13 — Hostname

Your hostname must be your 42 login followed by `42`:
```bash
hostnamectl set-hostname yourlogin42
# Also edit /etc/hosts to update it there
nano /etc/hosts
# Change the line: 127.0.1.1  yourlogin42
```

To change it during a review (as required):
```bash
hostnamectl set-hostname newname42
reboot
```

---

### Step 14 — Verify Everything

Run these checks before your defense:

```bash
# AppArmor running
/usr/sbin/aa-status

# SSH on port 4242, root login disabled
ss -tunlp | grep 4242
grep "Port 4242" /etc/ssh/sshd_config
grep "PermitRootLogin no" /etc/ssh/sshd_config

# UFW active, only 4242 open
ufw status verbose

# Password policy
chage -l yourlogin
chage -l root

# Groups
groups yourlogin    # should include sudo and user42

# Sudo config
cat /etc/sudoers.d/sudoconfig

# LVM
lsblk              # should show lvm and crypt types

# Monitoring script
bash /usr/local/bin/monitoring.sh
```

---

### Step 15 — Generate the signature.txt for Submission

Shut down your VM first (the signature changes when the VM runs).

On Linux:
```bash
sha1sum ~/VirtualBox\ VMs/yourvm/yourvm.vdi
```

On macOS:
```bash
shasum ~/VirtualBox\ VMs/yourvm/yourvm.vdi
```

On Mac M1 (UTM):
```bash
shasum ~/Library/Containers/com.utmapp.UTM/Data/Documents/yourvm.utm/Images/disk-0.qcow2
```

Paste the resulting hash into `signature.txt` at the root of your Git repository.

> **Important:** The signature changes every time you start the VM. Duplicate the `.vdi` file or use snapshots to preserve it for evaluations.

---

## Resources

### Documentation
- [Debian Official Documentation](https://www.debian.org/doc/)
- [Debian Reference Manual](https://www.debian.org/doc/manuals/debian-reference/)
- [LVM HOWTO](https://tldp.org/HOWTO/LVM-HOWTO/)
- [LUKS/dm-crypt documentation](https://gitlab.com/cryptsetup/cryptsetup)
- [UFW man page](https://manpages.debian.org/ufw)
- [PAM documentation](https://www.linux-pam.org/Linux-PAM-html/)
- [sudoers(5) man page](https://www.sudo.ws/man/1.8.15/sudoers.man.html)
- [AppArmor documentation](https://gitlab.com/apparmor/apparmor/-/wikis/Documentation)
- [cron(8) man page](https://manpages.debian.org/cron)
- [wall(1) man page](https://manpages.debian.org/wall.1.en.html)

### Useful Commands Reference
```bash
man ufw
man sshd_config
man sudoers
man pam_pwquality
man chage
man crontab
man lsblk
man ss
```

