# Home Lab — SafeLine WAF

> **Web security in practice:** I built a vulnerable website, attacked it,
> watched the attack get blocked, and learned how to read the log.
> Kali Linux (attacker) + Ubuntu Server (victim) + SafeLine WAF (defense).

![Status](https://img.shields.io/badge/status-completed-brightgreen)
![VirtualBox](https://img.shields.io/badge/VirtualBox-7.2-183A61)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420)
![Kali](https://img.shields.io/badge/Kali-Linux-557C94)
![SafeLine](https://img.shields.io/badge/SafeLine-WAF-00C4B4)
![DVWA](https://img.shields.io/badge/DVWA-vulnerable-red)

**English** | [Português](README.pt-BR.md)

This is my lab notebook. The goal is to be able to **rebuild everything from
scratch** and understand why each step exists, without memorizing commands.
I wrote it in the order I did it, including the mistakes that showed up along
the way — because the mistakes taught me the most.

- Base guide: [SafeLine WAF Guide (PDF)](https://drive.google.com/file/d/1XY_61VEH67QNWQ80lSS6bok2iZNGxg_y/view)
- Reference video: <https://youtu.be/N0dEC1nuWCQ>
- SafeLine (WAF): <https://waf.chaitin.com>
- DVWA: <https://github.com/digininja/DVWA>

---

## Table of contents

1. [What is this lab?](#1-what-is-this-lab)
2. [VirtualBox and the VMs](#2-virtualbox-and-the-vms)
3. [Preparing Ubuntu](#3-preparing-ubuntu)
4. [LAMP + DVWA](#4-lamp--dvwa)
5. [Local names: `/etc/hosts`](#5-local-names-etchosts)
6. [Self-signed certificate](#6-self-signed-certificate)
7. [Installing SafeLine WAF](#7-installing-safeline-waf)
8. [Publishing DVWA through the WAF](#8-publishing-dvwa-through-the-waf)
9. [Attacks and defenses](#9-attacks-and-defenses)
10. [SafeLine HTTP status codes](#10-safeline-http-status-codes)
11. [Problems I ran into](#11-problems-i-ran-into-and-how-i-fixed-them)
12. [Final checklist](#12-final-checklist)
13. [What I take to an interview](#13-what-i-take-to-an-interview)
14. [Next steps](#14-next-steps)
15. [Quick glossary](#15-quick-glossary)
16. [Ethics](#16-ethics)

---

## 1. What is this lab?

The lab cycle is:

```text
vulnerability → attack → detection → block → log analysis → rule tuning
```

- **DVWA** ((Damn Vulnerable Web Application)): an intentionally vulnerable
  web app. It is the target.
- **Kali Linux**: the "attacker" machine. It is where I send the requests from.
- **SafeLine WAF** ((Web Application Firewall)): an application firewall that
  sits **in front of** DVWA and decides what gets through.
- **Ubuntu Server**: the "victim" machine, running Apache, DVWA, and SafeLine.

This is **Purple Team** in practice: I attack to validate the defense, then
tune the defense based on the attack. It is not just "using a tool"; it is
understanding the whole path of a request.

### Final architecture

```mermaid
flowchart LR
    K["Kali Linux<br>203.0.113.41<br>(attacker)"]
    H["Linux Mint host<br>203.0.113.96"]
    W["SafeLine WAF<br>tengine :443"]
    P["SafeLine panel<br>:9443"]
    A["Apache + DVWA<br>203.0.113.44:8080"]

    K -->|"HTTPS 443"| W
    H -->|"HTTPS 9443"| P
    H -->|"SSH 22"| A
    W -->|"HTTP 8080"| A
```

In plain text:

```text
                 Host (my Linux Mint, 203.0.113.96)
                              |
                 lab network 203.0.113.0/24 (bridged, documentation range)
                    /                          \
        Kali 203.0.113.41              Ubuntu 203.0.113.44
        (attacker)                     ├── Apache + DVWA   :8080
                                       ├── SafeLine WAF    :443
                                       └── SafeLine panel  :9443
```

### Port map

| Port | Where | What it is |
|---|---|---|
| 22 | Ubuntu | SSH (host administration) |
| 8080 | Ubuntu | Apache + DVWA (backend) |
| 443 | Ubuntu | SafeLine WAF (HTTPS entry point) |
| 9443 | Ubuntu | SafeLine administration panel |

> **Privacy note:** the IPs below are fictional. I used the RFC 5737
> documentation range (`203.0.113.0/24`, TEST-NET-3) and blurred/redacted the
> IPs in the screenshots so I do not expose my real home network. In the lab they
> came from the router's DHCP and could change; when that happened, I updated
> the VMs' `/etc/hosts` and the WAF upstream.

### What I proved in the end

| Test | Result |
|---|---|
| DVWA directly on 8080 | SQL Injection works (lists every user) |
| DVWA through the WAF on 443 | The attack is blocked / the request is stopped |
| SafeLine log | Request recorded with IP, URL, payload, and action |
| Rate limit | A burst of requests triggers a challenge/block |
| Auth at the edge | Without login, the WAF answers `467` |
| IP deny rule | Kali receives `403` even without a payload |
| Removing the rule | Kali can access the site again |

---

## 2. VirtualBox and the VMs

### 2.1 Installing VirtualBox

I downloaded the official `.deb` from
<https://www.virtualbox.org/wiki/Downloads>.

**Problem I hit:** on Linux Mint 22.3 the codename is `zena`, and Oracle's
repository does not have `zena`. It only publishes packages for Ubuntu
codenames. Mint 22 is based on Ubuntu 24.04 (`noble`). Solution: download the
`.deb` for `noble` and install it locally.

```bash
# download (example)
curl -L -o ~/Downloads/virtualbox-7.2_noble_amd64.deb \
  "https://download.virtualbox.org/virtualbox/7.2.22/virtualbox-7.2_7.2.22-175245~Ubuntu~noble_amd64.deb"

# install
sudo apt install -y ~/Downloads/virtualbox-7.2_noble_amd64.deb
```

Because **Secure Boot** was enabled, the installer generated a **MOK**
((Machine Owner Key)) and asked for a password. On the first reboot, at the
blue MOK Manager screen: **Enroll MOK → Continue → Yes** and I typed the
password. Without that, the VirtualBox kernel modules do not load.

<p align="center">
  <img src="images/01-secure-boot-mok.png" alt="Secure Boot / MOK configuration prompt" width="760">
  <br>
  <em>The MOK prompt during installation. This is where I set the password used after reboot.</em>
</p>

### 2.2 Creating the VMs

I used **VDI** ((VirtualBox Disk Image)), the native VirtualBox format, with
**dynamically allocated** storage. The disk grows as needed instead of
reserving all the space up front.

| | Kali | Ubuntu Server |
|---|---|---|
| Type | Linux / Debian (64-bit) | Linux / Ubuntu (64-bit) |
| RAM | 2 GB | 4 GB (runs Docker + LAMP) |
| vCPU | 2 | 2 |
| Disk | 20 GB | 24 GB |

> The PDF says ~20 GB. I used 24 GB on Ubuntu because SafeLine runs in Docker
> and grows. Even so, the Ubuntu installer created the root filesystem with
> only half the disk and left the rest free in LVM — that caused a problem
> later (covered in section 7).

<p align="center">
  <img src="images/02-virtualbox-disco-vdi.png" alt="VirtualBox VDI disk creation screen, 20 GB" width="720">
  <br>
  <em>Creating the Kali VM disk: VDI, 20 GB, dynamically allocated.</em>
</p>

### 2.3 Network: bridged

Both VMs use **Adapter 1 → Bridged Adapter** on the host's physical interface
(in my case, the Ethernet cable `enp4s0`). This puts them on the same home
network, so they can see each other and have internet access — like two
computers plugged into the same switch.

```bash
# inside the VMs, to find the IPs
ip -4 addr show | grep inet
# or
ifconfig
```

Result:

- Ubuntu: `203.0.113.44`
- Kali: `203.0.113.41`

> **Why not NAT?** In NAT mode the VMs sit behind VirtualBox and do not
> receive connections from the home network. For Kali to attack Ubuntu by IP,
> and for me to reach the WAF panel from the host, bridged is the way.

### 2.4 SSH on Ubuntu

I checked **Install OpenSSH server** during installation. That lets me
administer the VM directly from the host, without switching windows:

```bash
ssh ubuntu-victim@203.0.113.44
```

---

## 3. Preparing Ubuntu

Inside Ubuntu (VM console or SSH):

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y net-tools openssl
```

- `apt update` refreshes the **list** of packages; `apt upgrade` installs the
  new versions.
- `net-tools` provides `ifconfig` (the guide uses it).
- `openssl` will be used to generate the certificate later.

---

## 4. LAMP + DVWA

**LAMP** = **L**inux + **A**pache + **M**ySQL + **P**HP. It is the classic
stack for running PHP web applications.

| Piece | Role in the lab |
|---|---|
| Linux (Ubuntu) | operating system |
| Apache | web server that receives requests |
| MySQL | DVWA database |
| PHP | language DVWA uses to talk to the database |

### 4.1 Install

```bash
sudo apt install -y apache2 php php-mysql mysql-server php-gd php-xml php-mbstring git
```

I added `php-gd`, `php-xml`, `php-mbstring`, and `git` to avoid warnings in
DVWA. Check:

```bash
apache2 -v | head -1
php -v | head -1
mysql --version
systemctl is-active apache2 mysql
ip -4 addr show | grep inet
```

`systemctl is-active` should answer `active` for both services. If it does
not, that is the first place to look.

> **I did not run** `mysql_secure_installation`. On Ubuntu the MySQL root user
> uses socket authentication (`sudo mysql` logs in without a password), and
> changing that would only get in the way of the next commands.

### 4.2 Download DVWA

```bash
cd /var/www/html
sudo git clone https://github.com/digininja/DVWA.git
```

`/var/www/html` is Apache's **DocumentRoot**: everything there becomes a URL.
That is why DVWA lives at `http://IP/DVWA/`.

### 4.3 Permissions (understanding 755 and 644)

The guide uses `chown -R www-data:www-data` and `chmod -R 755`. The `chown`
part is correct: Apache runs PHP as `www-data`, so it needs to own the files.
But `chmod -R 755` makes **every** file executable, which is unnecessary. I
did this instead:

```bash
sudo chown -R www-data:www-data /var/www/html/DVWA
sudo find /var/www/html/DVWA -type d -exec chmod 755 {} \;
sudo find /var/www/html/DVWA -type f -exec chmod 644 {} \;
```

**Why 755 for directories and 644 for files?**

- A directory needs the `x` ((execute)) bit so you can "enter" it (list its
  contents or traverse the path).
- A PHP file only needs to be **readable** by Apache; it does not need to be
  executable.
- **Never 777**: that gives write access to every user on the system. Since
  the owner is `www-data`, it can already write to `hackable/uploads/`, which
  is required for the lab's upload module.

### 4.4 Database configuration

The PDF shows the old syntax (`$DBMS`, `$db`, `$user`...). The current DVWA
uses a `$_DVWA[...]` array. The `.dist` file is only a **template**; DVWA
ignores `.dist` and reads `config.inc.php`, which is not in Git precisely so
passwords are not versioned. I created the real file:

```bash
cd /var/www/html/DVWA/config
sudo cp config.inc.php.dist config.inc.php
```

The default file already uses `db_user = dvwa` and `db_password = p@ssw0rd`.
To avoid editing anything, I created the database with those values:

```bash
sudo mysql
```

```sql
CREATE DATABASE dvwa;
CREATE USER 'dvwa'@'localhost' IDENTIFIED BY 'p@ssw0rd';
GRANT ALL PRIVILEGES ON dvwa.* TO 'dvwa'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

- `@'localhost'`: this user can only connect locally.
- `GRANT ... ON dvwa.*`: if DVWA is compromised, the damage stays inside the
  `dvwa` database (principle of least privilege).
- `FLUSH PRIVILEGES`: reloads permissions into memory.

### 4.5 Initialize

In the browser: `http://203.0.113.44/DVWA/setup.php` → **Create / Reset
Database**. Then log in with `admin` / `password`.

> The setup button **drops and recreates** the tables — that is what the
> warning in the config means.

<p align="center">
  <img src="images/03-dvwa-login-admin.png" alt="DVWA logged in as admin" width="760">
  <br>
  <em>DVWA up and logged in as <code>admin</code>, still on port 80.</em>
</p>

### 4.6 Move Apache to 8080

**Why?** SafeLine needs ports **80 and 443** to be the reverse proxy. So DVWA
moves from 80 to 8080.

```bash
sudo sed -i -E 's/^[[:space:]]*Listen[[:space:]]+80[[:space:]]*$/Listen 8080/' /etc/apache2/ports.conf
sudo sed -i 's/<VirtualHost \*:80>/<VirtualHost *:8080>/' /etc/apache2/sites-available/000-default.conf

grep -n "Listen" /etc/apache2/ports.conf
grep -n "VirtualHost" /etc/apache2/sites-available/000-default.conf

sudo apache2ctl configtest
sudo systemctl restart apache2
ss -ltnp | grep -E ':80|:8080'
```

> **Lesson:** my first `sed` with `s/^Listen 80$/.../` failed **silently**
> (probably an invisible trailing space on the line). The regex with
> `[[:space:]]` is more tolerant.
>
> `AH00558: Could not reliably determine the server's fully qualified
> domain name` is just a cosmetic warning; `Syntax OK` confirms the config.

DVWA is now at `http://203.0.113.44:8080/DVWA/`.

### 4.7 Extra table for SQLi practice

```bash
sudo mysql
```

```sql
USE dvwa;
CREATE TABLE test_users (
  id INT NOT NULL AUTO_INCREMENT,
  username VARCHAR(50) NOT NULL,
  password VARCHAR(50) NOT NULL,
  PRIMARY KEY (id)
);
INSERT INTO test_users (username, password) VALUES
('alice', 'alice123'),
('bob', 'bob123'),
('admin', 'admin123');
EXIT;
```

It is a separate target for practicing `UNION SELECT` without touching DVWA's
real table. Training only, not production.

---

## 5. Local names: `/etc/hosts`

On **both** VMs (each machine has its own `/etc/hosts`):

```bash
sudo nano /etc/hosts
```

Add:

```text
203.0.113.44  dvwa.local www.dvwa.local
```

In `nano`: `Ctrl+O`, `Enter` to save, and `Ctrl+X` to exit.

Test:

```bash
getent hosts www.dvwa.local
ping -c 2 www.dvwa.local
```

**Why it works:** `/etc/nsswitch.conf` resolves through `files` (the
`/etc/hosts` file) before DNS. On Kali, `.local` names can also fall back to
mDNS; that is why the hosts entry is the reliable option.

<p align="center">
  <img src="images/04-kali-hosts-erro.png" alt="Name resolution error on Kali" width="720">
  <br>
  <em>The error that appears when Kali's <code>/etc/hosts</code> does not have the domain yet.</em>
</p>

---

## 6. Self-signed certificate

The WAF will terminate TLS ((Transport Layer Security)) on 443 and speak plain
HTTP to Apache on 8080. For that it needs a certificate.

```bash
sudo mkdir -p /etc/ssl/dvwa
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/dvwa/dvwa.key \
  -out /etc/ssl/dvwa/dvwa.crt \
  -subj "/C=BR/ST=SP/L=Sao Paulo/O=HomeLab/OU=Lab/CN=www.dvwa.local" \
  -addext "subjectAltName=DNS:www.dvwa.local,DNS:dvwa.local,IP:203.0.113.44"

sudo chmod 600 /etc/ssl/dvwa/dvwa.key
sudo chmod 644 /etc/ssl/dvwa/dvwa.crt
```

| Flag | Why |
|---|---|
| `-x509` | generates a certificate directly, not a request (CSR) |
| `-nodes` | **passwordless** key, otherwise the WAF cannot use it unattended |
| `-subj` | fills in the fields without prompting |
| `-addext subjectAltName` | **SAN** ((Subject Alternative Name)), the field browsers actually check |

**Key vs certificate:** the `.crt` is public; the `.key` is secret (that is
why `600`). Whoever has the key can impersonate the server.

**Self-signed** = `subject` and `issuer` are the same. The browser warns, but
the traffic is encrypted.

---

## 7. Installing SafeLine WAF

### 7.1 Before

```bash
sudo ss -ltnp | grep -E ':80|:443|:9443'   # should be empty
df -h /                                     # needs ~5 GB free
```

`ss` shows what is listening on each port. If 80 or 443 is already taken, the
WAF cannot start.

**Problem I hit:** the installer complained about disk space. Ubuntu had
created the root filesystem with half the disk (11 GB out of 22 GB) and left
the rest free in LVM ((Logical Volume Manager)). I fixed it like this:

```bash
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
df -h /
```

If `df` shows unpartitioned space on the disk, the path is
`growpart` → `pvresize` → `lvextend` → `resize2fs`.

<p align="center">
  <img src="images/08-safeline-disco-insuficiente.png" alt="SafeLine installer disk space error" width="760">
  <br>
  <em>The <code>Insufficient disk capacity of "/data/safeline"</code> error: LVM had free space, but the root filesystem did not.</em>
</p>

**Snapshot** before installing: `ubuntu-pre-waf`. A snapshot is VirtualBox's
time machine — if something goes wrong, I am back in seconds.

### 7.2 Installation

```bash
bash -c "$(curl -fsSLk https://waf.chaitin.com/release/latest/manager.sh)" -- --en
```

- Menu: **1 (INSTALL)**.
- Docker not installed: **y**.
- Path: **Enter** (default `/data/safeline`).
- Docker already installed from a previous attempt: it goes straight to the menu.

<p align="center">
  <img src="images/05-safeline-instalador.png" alt="SafeLine installer main menu" width="760">
  <br>
  <em>The SafeLine installer. Option <code>1</code> is INSTALL.</em>
</p>

<p align="center">
  <img src="images/06-safeline-docker-prompt.png" alt="Installer asking whether to install Docker" width="760">
  <br>
  <em>It detected Docker was missing and asked whether it could install it.</em>
</p>

<p align="center">
  <img src="images/07-safeline-caminho.png" alt="Installer asking for the installation path" width="760">
  <br>
  <em>Pressing Enter with no text accepts the default <code>/data/safeline</code>.</em>
</p>

At the end it prints the user (`admin`), a generated password, and the panel
URL (`https://203.0.113.44:9443`). **I wrote the password down and changed it
later.**

> **Security:** `curl | bash` executes remote code. In a lab with snapshots,
> fine. In production, download it, read it, and check it first.
>
> If you lose the password:
> `sudo docker exec safeline-mgt /app/mgt-cli reset-admin --once`

### 7.3 What came up

```bash
sudo docker ps --format 'table {{.Names}}\t{{.Status}}'
sudo ss -ltnp | grep -E ':80|:443|:9443'
```

| Container | Role |
|---|---|
| `safeline-tengine` | proxy (nginx fork) listening on 80/443 |
| `safeline-mgt` | panel on 9443 |
| `safeline-detector` | analyzes and classifies attacks |
| `safeline-pg` | PostgreSQL (rules and logs) |
| `chaos`, `fvm`, `luigi` | internal support |

---

## 8. Publishing DVWA through the WAF

### 8.1 Import the certificate

The panel runs on the **host**, and the file is inside the **VM**. I copied it:

```bash
scp ubuntu-victim@203.0.113.44:/etc/ssl/dvwa/dvwa.crt ~/Downloads/
```

The key is `600 root:root`, so normal `scp` cannot read it. I used sudo on the
VM:

```bash
ssh ubuntu-victim@203.0.113.44 'sudo -S cat /etc/ssl/dvwa/dvwa.key' > ~/Downloads/dvwa.key
chmod 600 ~/Downloads/dvwa.key
```

In the panel: **Certificates → Add** → upload `.crt` and `.key`.

<p align="center">
  <img src="images/10-safeline-certificado-erro-pem.png" alt="PEM error after typing the filename" width="760">
  <br>
  <em>The <code>tls: failed to find any PEM data</code> error: I typed the filename instead of uploading the content.</em>
</p>

> **Mistake I made:** I typed the **filename** into the box instead of using
> the upload button. The box expects the **PEM content**
> (`-----BEGIN CERTIFICATE-----`), not the filename. Use the
> **Upload Cert File** and **Upload Key File** buttons.

### 8.2 Create the application

`tengine` only opens 80/443 after an application is registered.

In the panel: **Applications → Add Application**:

| Field | Value |
|---|---|
| Domain | `www.dvwa.local` |
| Port | `443` / HTTPS (one entry only) |
| SSL Cert | the imported certificate |
| Access method | **Reverse Proxy** |
| Upstream | `http://203.0.113.44:8080` |
| Application Name | `DVWA` |

- Upstream **without a path** and **without a trailing slash**.
- `http`, not `https` (WAF→DVWA is plain HTTP).
- Only 443: the guide says to remove 80.

<p align="center">
  <img src="images/09-safeline-add-application.png" alt="SafeLine Add Application form" width="720">
  <br>
  <em>Registering the application: domain, 443/HTTPS, Reverse Proxy, and upstream on 8080.</em>
</p>

After that: `sudo ss -ltnp | grep :443` should show `nginx`/tengine.

### 8.3 Test

```bash
# from Kali
curl -k -I https://www.dvwa.local/
curl -k -I https://203.0.113.44/
```

Expected: `200`. The response includes `Set-Cookie: sl-session=...` (the WAF
cookie) and **does not** include Apache's `Server` header — the WAF removed
it.

<p align="center">
  <img src="images/11-kali-curl-200.png" alt="curl -I showing 200 OK and the sl-session cookie" width="760">
  <br>
  <em>Both requests returning <code>200 OK</code> and the WAF's <code>sl-session</code> cookie.</em>
</p>

---

## 9. Attacks and defenses

### 9.1 SQL Injection (baseline vs. protected)

At DVWA **low** security, the query is built like this:

```sql
SELECT first_name, last_name FROM users WHERE user_id = '$id';
```

Payload:

```text
1' OR '1'='1
```

It becomes:

```sql
... WHERE user_id = '1' OR '1'='1';
```

`'1'='1'` is always true → it returns **every** user. That is SQLi
((SQL Injection)).

<p align="center">
  <img src="images/12-dvwa-sqli-payload.png" alt="DVWA SQL Injection page with the payload" width="720">
  <br>
  <em>The payload entered in DVWA, accessing port 8080 directly (no WAF).</em>
</p>

**Without the WAF (direct):**

```text
http://203.0.113.44:8080/DVWA/vulnerabilities/sqli/
```

→ lists every user. Vulnerability confirmed.

**With the WAF:**

```text
https://www.dvwa.local/DVWA/vulnerabilities/sqli/
```

→ the WAF stops the request. The panel showed **BLK TD: 1** (one request
blocked that day), and the event shows up under **Attacks** / **Access Log**,
depending on the period filter.

<p align="center">
  <img src="images/14-safeline-dashboard-bloqueio.png" alt="DVWA application detail in SafeLine with RQST 21 and BLK 1" width="900">
  <br>
  <em>The application panel: <code>RQST TD: 21</code>, <code>BLK TD: 1</code>, and the "Attacks will be blocked" mode.</em>
</p>

> **Heads-up:** the current DVWA defaults to **`impossible`** security (not
> `low`). If you do not change it under *DVWA Security*, the test will not
> work. It is also worth testing `1` before the payload, to separate "broken
> app" from "attack".
>
> In my test, the **Attacks** tab did not show a classified event right away.
> That can happen because of the period filter, or because the block came
> from volume/anti-bot control instead of the signature detector. The **BLK**
> counter and the `Access Log` are the most reliable source for whether the
> request was stopped.

### 9.2 HTTP Flood (rate limit)

**Concept:** *rate limiting* — limiting how many requests an IP can make in a
time window. Without it, an attacker can take the service down with volume,
without exploiting any bug at all.

Panel → `Applications → DVWA → Security → HTTP FLOOD` →
**Rate Limiting: CUSTOMIZE** → enable **Basic Access Limit** → **EDIT** and
lower the limit (e.g., 20 requests / 10 s).

<p align="center">
  <img src="images/15-safeline-http-flood.png" alt="SafeLine HTTP Flood configuration" width="820">
  <br>
  <em>The three options: Access Limiting (volume), Attack Limiting (attacks), and Error Limiting (403/404).</em>
</p>

Test from Kali:

```bash
seq 1 200 | xargs -P 30 -n 1 curl -sk -m 3 --connect-timeout 2 -o /dev/null \
  -w "%{http_code}\n" https://www.dvwa.local/DVWA/login.php
```

| Part | Meaning |
|---|---|
| `seq 1 200` | generates 200 numbers |
| `xargs -P 30` | up to 30 executions in parallel |
| `-n 1` | one execution per line |
| `-m 3` | 3 s total timeout |
| `--connect-timeout 2` | connection timeout |
| `-w "%{http_code}\n"` | prints only the HTTP status code |

`xargs` turns each line into one `curl` execution; with `-P 30`, up to 30 are
"in flight" at the same time. It is not a fixed 30 req/s rate: the real rate
depends on each response's latency.

After the limit: **anti-bot challenge**. To count the status codes:

```bash
... | sort | uniq -c
```

> **Lesson:** `sort` only prints at the end; if something hangs, the screen
> stays empty. That is why you should always use `-m`/`--connect-timeout` in a
> flood.
>
> **Lesson 2:** without a timeout, one stuck connection can hold the entire
> `xargs` for minutes.

The other limits in the menu:

- **Attack Limiting**: bans an IP that accumulates attack blocks.
- **Error Limiting**: bans an IP that generates too many 403/404 responses
  (careful with scanners).
- **Waiting Room**: queues excess traffic during spikes.

### 9.3 Auth (login at the edge)

`Auth` → create authentication → `Applications → DVWA → Security` → **AUTH**.

With that, any request without an authenticated session receives **467**.
That is what happened when I turned it off and tested: `curl` does not log
in, so it does not get through. In the browser, the WAF shows the login screen
**before** DVWA.

<p align="center">
  <img src="images/19-kali-467.png" alt="curl returning 467 and then 302" width="720">
  <br>
  <em>The WAF's <code>467</code> (auth), and after disabling AUTH, DVWA's own <code>302</code>.</em>
</p>

### 9.4 Deny by IP

`Allow & Deny` shows **EVENTS/LOGS** (history). To create a rule:
**CUSTOM RULES → Add rules**:

<p align="center">
  <img src="images/16-safeline-allow-deny-eventos.png" alt="Allow & Deny events screen, empty" width="900">
  <br>
  <em>The EVENTS screen starts empty; rules live under <code>CUSTOM RULES</code>, in the top-right corner.</em>
</p>

| Field | Value |
|---|---|
| Type | **Deny Rule** |
| Name | `Block Kali` |
| Insert Position | `First` |
| Match Target | `Source IP` |
| Operator | `Equals` |
| Content | Kali's IP (`203.0.113.41`) |

<p align="center">
  <img src="images/17-safeline-add-deny-rule.png" alt="Deny Rule creation form" width="820">
  <br>
  <em>Select <strong>Deny Rule</strong>, use <code>Source IP</code>, and enter Kali's IP.</em>
</p>

Test from Kali:

```bash
curl -sk -o /dev/null -w "%{http_code}\n" https://www.dvwa.local/DVWA/
```

→ **403**.

The event appears under `Allow & Deny → EVENTS` with IP, URL, hit count, and
even the full request (`User-Agent: curl/...`). An interesting detail:
**JA4 fingerprint**, which identifies the client by its TLS handshake, not
just by the User-Agent.

<p align="center">
  <img src="images/18-safeline-deny-evento.png" alt="Deny Rule event showing IP, URL, and JA4" width="820">
  <br>
  <em>The block event: IP <code>203.0.113.41</code>, URL, JA4 fingerprint, and the full request.</em>
</p>

> Remove the rule after testing, otherwise Kali stays blocked and gets in the
> way of the next steps.

---

## 10. SafeLine HTTP status codes

The WAF uses its own status codes (they do not come from Apache):

| Code | Meaning |
|---|---|
| 200 | passed through and the upstream answered |
| 302 | the upstream redirected (e.g., DVWA → login) |
| 403 | blocked by an attack rule or deny rule |
| 429 | rate limit: IP banned |
| 465 | waiting room |
| 466 | maintenance |
| **467** | **authentication page** (Auth enabled) |
| 468 | anti-bot challenge |

Knowing the difference prevents misdiagnosis: `467` is not a DVWA bug, it is
the WAF asking for a login; `403` is a block; `429` is punishment for volume.

<p align="center">
  <img src="images/20-kali-302-login.png" alt="curl showing 302 on DVWA and 200 on login.php" width="720">
  <br>
  <em>After disabling AUTH: <code>302</code> on <code>/DVWA/</code> and <code>200</code> on <code>login.php</code>.</em>
</p>

---

## 11. Problems I ran into (and how I fixed them)

| Problem | Cause | Fix |
|---|---|---|
| `404 Release` in the Oracle repo | Mint uses `zena`, Oracle only publishes Ubuntu | download the `noble` `.deb` |
| `apt-key is deprecated` | key in `trusted.gpg` | use the local `.deb`; remove repo/key |
| `sed` for `Listen 80` did nothing | invisible trailing space on the line | regex with `[[:space:]]` |
| `AH00558` in Apache | no `ServerName` | cosmetic; optional `ServerName localhost` |
| Installer: "Insufficient disk capacity" | LVM root with half the disk | `lvextend` + `resize2fs` |
| `scp` of the key: Permission denied | `.key` is `600 root:root` | `ssh ... 'sudo -S cat ...' > local` |
| `failed to find any PEM data` | I typed the filename | upload the `.crt`/`.key` (or paste PEM) |
| DVWA 500 on SQLi | wrong security level / typo in payload | check the level and test `1` first |
| `467` instead of `200` | AUTH enabled in the WAF | disable AUTH or authenticate |
| Flood "prints nothing" | no timeout + `sort` holding output | use `-m`/`--connect-timeout` and test without `sort` |

<p align="center">
  <img src="images/13-dvwa-erro-500.png" alt="DVWA 500 error in the browser" width="720">
  <br>
  <em>The 500 I got when I typed the payload wrong. The Apache log is what reveals the real cause.</em>
</p>

### How I debug a 500

1. Reproduce the error in the browser.
2. On Ubuntu, read the log:

```bash
sudo tail -n 50 /var/log/apache2/error.log
```

3. Separate "broken app" from "attack blocked":
   - `1` → should return the admin row;
   - `1' OR '1'='1` → should return everyone at `low` level.

---

## 12. Final checklist

- [x] VirtualBox installed (MOK/Secure Boot handled)
- [x] Kali and Ubuntu bridged on the same network
- [x] Ubuntu with SSH
- [x] LAMP working
- [x] DVWA on `:8080`
- [x] `/etc/hosts` on both VMs
- [x] Self-signed certificate
- [x] SafeLine installed (80/443/9443)
- [x] Application published with certificate and upstream
- [x] SQLi blocked
- [x] Rate limit tested
- [x] Auth tested
- [x] IP deny rule tested
- [x] `lab-final` snapshot
- [x] Test rules removed (deny rule, auth, custom rate limit)

Final VirtualBox snapshot: **`lab-final`**.

> **What "test rules disabled" means:** while testing I created temporary
> controls: the `Block Kali` deny rule, the edge AUTH, and a very low rate
> limit on HTTP Flood. If they stay on, Kali keeps getting `403`/`467` and the
> lab stops behaving like the normal setup. So at the end I removed the deny
> rule, turned AUTH off, and put the rate limit back to the default.

> **Why a snapshot?** It saves the VM state (disk + memory) and lets me return
> exactly to "everything working" after any experiment.

---

## 13. What I take to an interview

> "I built a home lab with Kali and Ubuntu Server on a bridged network. I
> published DVWA behind SafeLine WAF as a reverse proxy with a self-signed TLS
> certificate, moving the backend to port 8080. I simulated SQL Injection,
> validated the block, and analyzed the logs. I also configured rate limiting,
> edge authentication, and an IP deny rule, testing each control with HTTP
> requests."

Concepts worth mentioning: **reverse proxy, TLS termination, WAF, SQLi, rate
limiting, allow/deny list, log analysis, Purple Team**.

### What each layer does

| Layer | Example in the lab |
|---|---|
| Application | DVWA vulnerable to SQLi |
| Transport | TLS with a self-signed certificate |
| Proxy | WAF in front, backend on 8080 |
| Detection | SQLi signature + logs |
| Volume control | rate limiting / anti-bot |
| Access control | allow/deny by IP |

### Commands I used the most

```bash
# network
ip -4 addr show | grep inet
getent hosts www.dvwa.local

# services
systemctl is-active apache2 mysql
sudo ss -ltnp | grep -E ':443|:8080|:9443'
sudo docker ps --format 'table {{.Names}}\t{{.Status}}'

# logs
sudo tail -n 50 /var/log/apache2/error.log

# quick WAF test
curl -sk -o /dev/null -w "%{http_code}\n" https://www.dvwa.local/DVWA/
curl -k -I https://www.dvwa.local/
```

---

## 14. Next steps

- PortSwigger Web Security Academy (web, free)
- TryHackMe (guided paths)
- OWASP Juice Shop (another target)
- OWASP Top 10 (vocabulary)
- Automation: a login + attack script with `curl` or Playwright

---

## 15. Quick glossary

| Acronym | Meaning |
|---|---|
| **WAF** | Web Application Firewall |
| **DVWA** | Damn Vulnerable Web Application |
| **LAMP** | Linux, Apache, MySQL, PHP |
| **SQLi** | SQL Injection |
| **XSS** | Cross-Site Scripting |
| **TLS** | Transport Layer Security |
| **SAN** | Subject Alternative Name |
| **MOK** | Machine Owner Key |
| **LVM** | Logical Volume Manager |
| **RPS** | Requests per Second |
| **CSRF** | Cross-Site Request Forgery |
| **JA4** | TLS client fingerprint (identifies how the client negotiates TLS) |
| **SOC** | Security Operations Center |
| **Purple Team** | Red + Blue working together |

---

## 16. Ethics

Everything in this lab was done on **my own** machines, on **my own**
network, against **intentionally vulnerable** targets (DVWA). Real attacks
without authorization are a crime. Checking for authorization before testing
is the habit that separates a security test from an incident.

---

### Credits

Based on the guide by **Royden Rebello (TheSocialDork)** and the SafeLine
documentation. Written by me during the lab to consolidate what I learned.
The screenshots are from my own environment.
