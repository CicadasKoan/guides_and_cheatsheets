# Tool Flags Cheatsheet

The flags you actually use for the common CTF tools, with what each one does. Not the full man page — just the ones worth remembering. Lab/authorized targets only.

Everywhere below: `<target>` = IP or hostname, `YOUR_IP` = your tun0/VPN address (`ip a | grep tun0`).

---

## RustScan

Fast port finder — use it to spot open ports, then hand them to nmap.

```bash
rustscan -a <target>
rustscan -a <target> -r 1-65535 -- -sC -sV      # everything after -- goes to nmap
```

| Flag | Does |
|---|---|
| `-a` | address (the target) |
| `-p 80,443` | only these ports |
| `-r 1-1000` | port range |
| `-b 500` | batch size — lower it if a box/VPN is flaky |
| `-t 2000` | timeout in ms |
| `--` | everything after this is passed straight to nmap |
| `--ulimit 5000` | raise open-file limit so it scans faster |

---

## Nmap

The workhorse. RustScan finds the doors fast; nmap tells you what's behind them.

```bash
nmap -p 22,80,445 -sC -sV -oN nmap.txt <target>    # targeted, after you know the ports
nmap -p- -oN allports.txt <target>                 # every TCP port
nmap -sU --top-ports 20 -oN udp.txt <target>       # UDP (slow — top ports only)
```

| Flag | Does |
|---|---|
| `-sC` | run default scripts (banners, anon FTP, SMB info…) |
| `-sV` | **version detection** — the money flag |
| `-p 80,443` | specific ports · `-p-` = all 65535 |
| `-sU` | UDP scan |
| `-A` | aggressive: OS detect + scripts + version + traceroute |
| `-O` | OS detection only |
| `-Pn` | skip ping — use when a box blocks ping but you know it's up |
| `-oN file` | save normal output (always do this) · `-oA base` = all 3 formats |
| `-T4` | faster timing (0 slow … 5 reckless; 4 is the usual) |
| `-sS` | SYN "stealth" scan (needs sudo; default when root) |
| `--script <name>` | run a specific NSE script, e.g. `--script vuln` |
| `-v` | verbose (watch it work) |

Common combo to remember: **`-sC -sV -oN nmap.txt`**.

---

## ffuf

Fast web fuzzer. `FUZZ` is the placeholder the wordlist drops into — put it wherever you're fuzzing (path, vhost, param, etc.).

```bash
ffuf -u http://<target>/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt
ffuf -u http://<target> -H "Host: FUZZ.box.htb" -w subdomains.txt -fs 1234   # vhosts
```

| Flag | Does |
|---|---|
| `-u` | URL, with `FUZZ` where the list goes |
| `-w` | wordlist (`-w list.txt:FUZZ` to name the keyword) |
| `-H "..."` | add a header (vhost fuzzing lives here) |
| `-X POST` | HTTP method |
| `-d 'a=FUZZ'` | POST body data |
| `-e .php,.txt,.html` | append extensions |
| `-mc 200,301,302` | **match** only these status codes |
| `-fc 404,403` | **filter out** these status codes |
| `-fs 1234` | filter out responses of this **size** — kills false positives |
| `-fw 12` | filter by word count · `-fl 5` by line count |
| `-ac` | auto-calibrate (auto-figure the junk to filter) |
| `-recursion` | recurse into found dirs |
| `-t 40` | threads |

The usual workflow: run it, see one size repeating everywhere (false positives), then add `-fs <that size>` and run again.

---

## Gobuster

Directory/file/DNS brute-forcer. Pick a mode first (`dir`, `dns`, `vhost`).

```bash
gobuster dir -u http://<target> -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt -x php,txt
```

| Flag | Does |
|---|---|
| `dir` / `dns` / `vhost` | mode (first word after `gobuster`) |
| `-u` | target URL |
| `-w` | wordlist |
| `-x php,txt,html` | extensions to try |
| `-t 50` | threads |
| `-s 200,204,301` | status codes to show (`-b` to blacklist instead) |
| `-k` | ignore SSL cert errors (https boxes) |
| `-o file` | save output |
| `-r` | follow redirects |

---

## feroxbuster

Like gobuster but **recursive by default** — it digs into folders it finds. Good default web buster.

```bash
feroxbuster -u http://<target> -w /usr/share/seclists/Discovery/Web-Content/common.txt -x php,txt
```

| Flag | Does |
|---|---|
| `-u` | URL |
| `-w` | wordlist |
| `-x php,txt` | extensions |
| `-d 2` | recursion depth (how deep to dig) |
| `-t 50` | threads |
| `-s 200,301` | only show these codes |
| `-C 404` | filter out these codes |
| `-k` | ignore SSL errors |
| `-o file` | save output |

---

## Hydra

Online password brute-forcer. **CTF boxes only** — it's loud and gets you blocked on anything real. The service goes last.

```bash
hydra -l admin -P /usr/share/wordlists/rockyou.txt <target> ssh
hydra -L users.txt -P pass.txt <target> http-post-form "/login:user=^USER^&pass=^PASS^:Invalid"
```

| Flag | Does |
|---|---|
| `-l user` | single username · `-L users.txt` = list |
| `-p pass` | single password · `-P rockyou.txt` = list |
| `-s 8080` | custom port |
| `-t 4` | parallel tasks (lower it — too high = failures) |
| `-f` | stop at the first valid login |
| `-V` | show every attempt · `-vV` = verbose |
| service | `ssh`, `ftp`, `smb`, `http-post-form`, `http-get`… (last arg) |

For `http-post-form` the string is `"path:body-with-^USER^-and-^PASS^:failure-text"` — failure-text is a word that appears on a *failed* login.

---

## Netcat (nc)

Swiss-army knife: listener, banner grab, port check, file transfer.

```bash
nc -lvnp 4444              # listener (catch a reverse shell)
nc -nv <target> 80         # connect / grab a banner
nc -vz <target> 22         # just check if a port's open
```

| Flag | Does |
|---|---|
| `-l` | listen mode |
| `-v` | verbose (`-vv` more) |
| `-n` | no DNS (use raw IPs, faster) |
| `-p 4444` | port |
| `-z` | zero-I/O — just test if the port's open, don't connect |
| `-e /bin/bash` | run a program on connect (only some builds have `-e`) |
| `-w 3` | timeout in seconds |

Transfer a file: receiver `nc -lvnp 4444 > file`, sender `nc <ip> 4444 < file`.

---

## smbclient

List and browse SMB shares.

```bash
smbclient -L //<target>/ -N          # list shares, no password (null session)
smbclient //<target>/share -N        # connect to a share anonymously
```

| Flag | Does |
|---|---|
| `-L //host/` | list shares |
| `-N` | no password (null/anonymous) |
| `-U user` | connect as a user (`-U 'user%password'` to inline it) |
| `//host/share` | connect to a specific share |

Inside a share: `ls`, `get <file>`, `put <file>` (if writable), `recurse ON; mget *`.

---

## enum4linux

One shot that pulls SMB users, shares, groups, and password policy.

```bash
enum4linux -a <target>        # -a = do everything (start here)
```

| Flag | Does |
|---|---|
| `-a` | all basic enumeration (the one you want) |
| `-U` | users only |
| `-S` | shares only |
| `-G` | groups only |
| `-P` | password policy |
| `-u` / `-p` | username / password if you have creds |

(`enum4linux-ng` is the newer, cleaner rewrite — same idea.)

---

## Quick "which flag again?" index

| I want to… | Tool + flag |
|---|---|
| Scan all ports | `nmap -p-` / `rustscan -r 1-65535` |
| Get service versions | `nmap -sV` |
| Scan a box that blocks ping | `nmap -Pn` |
| Filter fuzzing false positives by size | `ffuf -fs <size>` |
| Fuzz vhosts | `ffuf -H "Host: FUZZ.box.htb"` |
| Recurse a web dir scan | `feroxbuster -d 2` (feroxbuster recurses by default) |
| Stop brute force at first hit | `hydra -f` |
| Catch a reverse shell | `nc -lvnp 4444` |
| List SMB shares with no creds | `smbclient -L //host/ -N` |
| Everything SMB at once | `enum4linux -a` |

Save output while you work (`-oN`, `-o`, or `| tee`) so you're reading files later, not rerunning scans.
