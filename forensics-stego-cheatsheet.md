# Forensics & Steganography Cheatsheet

For the forensics/stego side of CTFs — pulling hidden data out of files, packet captures, and memory dumps. Lab/CTF files only.

Forensics challenges reward **patience and a checklist**. The data is almost always *there* — you just haven't looked at it the right way yet. Run the triage flow on every file before you do anything clever.

---

## The triage flow (run on EVERY file first)

```bash
file suspicious            # what is it really? (extension lies)
exiftool suspicious        # metadata — comments, GPS, author, hidden fields
strings -n 8 suspicious    # readable text ≥8 chars (flags hide here constantly)
strings -e l suspicious    # little-endian unicode strings (also try -e b)
binwalk suspicious         # files hidden inside the file
binwalk -e suspicious      # ...and extract them
xxd suspicious | head      # look at the raw bytes / magic header
```

If those five don't give it up, *then* you move to the specific tool for the file type. 90% of easy forensics challenges fall to `strings`, `exiftool`, or `binwalk`.

---

## File signatures / magic bytes

Files are identified by their first few bytes, not the extension. If `file` says something weird, check the header with `xxd` — a wrong or missing signature is a huge hint (someone renamed or corrupted it on purpose).

| File | Magic (hex) | ASCII |
|---|---|---|
| PNG | `89 50 4E 47` | `.PNG` |
| JPG | `FF D8 FF` | |
| GIF | `47 49 46 38` | `GIF8` |
| PDF | `25 50 44 46` | `%PDF` |
| ZIP / Office / APK | `50 4B 03 04` | `PK..` |
| ELF (Linux bin) | `7F 45 4C 46` | `.ELF` |
| RAR | `52 61 72 21` | `Rar!` |

Fix a broken file by repairing its header in a hex editor (`hexedit`, `xxd` round-trip, or **CyberChef**). A "corrupt" PNG with a bad first byte is a classic.

---

## Hex, binary, XOR & encoding

### Viewing / editing bytes
```bash
xxd file | head              # hex + ASCII side by side
xxd file > file.hex          # dump to text, edit, then...
xxd -r file.hex > file.new   # ...rebuild the binary
hexedit file                 # interactive hex editor
```

### Encodings you'll meet constantly
```bash
echo 'aGVsbG8=' | base64 -d          # base64 (ends in = often)
echo 'NBSWY3DP' | base32 -d          # base32 (all caps A-Z 2-7)
echo '68656c6c6f' | xxd -r -p        # hex → text
echo -n 'hello' | xxd -p             # text → hex
```
Spot them: base64 uses `A-Za-z0-9+/=`, base32 is `A-Z2-7`, hex is `0-9a-f`. ROT13/Caesar, binary (`01000001`), and decimal ASCII are all common too.

### XOR
XOR is the bread-and-butter CTF cipher: data XOR key = cipher, and cipher XOR key = data (same operation both ways). If you have a few known plaintext bytes (like a file header, or `CTF{`), XOR them against the cipher to **recover the key**, then XOR the whole thing.

```bash
# quick single-byte XOR brute in python
python3 -c "d=open('f','rb').read()
for k in range(256):
    print(k, bytes(b^k for b in d)[:40])"
```
For anything XOR, multi-byte keys, or chained encodings — **CyberChef** (the "XOR Brute Force" and "Magic" operations) is faster than scripting. Learn CyberChef; it's the single most useful forensics tool there is.

---

## Steganography

### Images
```bash
exiftool image.png           # metadata/comments first, always
strings image.png | less     # hidden text
binwalk -e image.png         # appended/embedded files (a zip glued to a jpg is classic)

# steghide — hides data in jpg/bmp/wav/au, password-protected
steghide info image.jpg                       # is something embedded?
steghide extract -sf image.jpg                # extract (prompts for passphrase)
stegseek image.jpg rockyou.txt                # brute the steghide passphrase (fast!)

# PNG/BMP LSB and colour-plane tricks
zsteg image.png              # LSB stego in PNG/BMP — try this on every PNG
zsteg -a image.png           # all methods
```
- **stegsolve** (Java) — flip through colour planes/bit planes by eye; hidden images pop out.
- **Aperi'Solve** (aperisolve.com) — online, runs zsteg/steghide/binwalk/exiftool all at once. Great first pass.
- Hidden passphrase for steghide? It's usually in the challenge text, the image metadata, or crackable with **stegseek + rockyou**.

### Audio
- **Look at the spectrogram** — text/images are often drawn into the sound. Open in **Audacity** (Spectrogram view) or **Sonic Visualiser**. This is *the* audio-stego move.
- `steghide` also hides in `.wav`/`.au`.
- Listen for **DTMF tones** (phone dial tones → numbers) or **Morse code**.

### Text / whitespace
- **snow** — hides data in trailing whitespace.
- Zero-width characters (invisible Unicode) — paste into a tool that reveals them, or check with a hex view.

---

## Network / PCAP forensics

You're handed a `.pcap` — find the creds, the file, or the flag in the traffic.

### Wireshark (GUI — the main tool)
- **Follow → TCP Stream** (right-click a packet) — reconstructs a whole conversation; this is where you'll find most flags.
- **File → Export Objects → HTTP** — pull files that were transferred.
- **Statistics → Conversations / Protocol Hierarchy** — see what's in the capture.
- Filters you'll actually type: `http`, `http.request`, `ftp`, `tcp.port == 21`, `dns`, `ip.addr == 10.10.10.5`, `frame contains "password"`.

### tshark / tcpdump (CLI)
```bash
tshark -r capture.pcap -Y 'http.request' -T fields -e http.host -e http.request.uri
tshark -r capture.pcap -Y 'ftp'                 # watch an FTP login in cleartext
tcpdump -r capture.pcap -A | less               # dump payloads as ASCII
```
Credentials in HTTP/FTP/Telnet are plaintext — grep the stream. USB captures (keystrokes) and extracted files show up here too.

---

## Memory forensics — Volatility

You're given a RAM dump (`.raw`, `.mem`, `.vmem`). Volatility pulls processes, files, and secrets out of it.

### Volatility 3 (current)
```bash
python3 vol.py -f dump.raw windows.info               # OS/build (vol3 auto-detects)
python3 vol.py -f dump.raw windows.pslist             # running processes
python3 vol.py -f dump.raw windows.pstree             # process tree
python3 vol.py -f dump.raw windows.cmdline            # command lines (args = clues)
python3 vol.py -f dump.raw windows.filescan           # files in memory
python3 vol.py -f dump.raw windows.dumpfiles --virtaddr 0x...   # carve one out
python3 vol.py -f dump.raw windows.hashdump           # local password hashes
python3 vol.py -f dump.raw windows.netscan            # network connections
```

### Volatility 2 (older boxes/challenges still use it)
```bash
vol.py -f dump.raw imageinfo                # FIND THE PROFILE FIRST
vol.py -f dump.raw --profile=Win7SP1x64 pslist
vol.py -f dump.raw --profile=Win7SP1x64 cmdscan      # console history
vol.py -f dump.raw --profile=Win7SP1x64 filescan
```
Vol2's #1 gotcha: you must get the **profile** right (`imageinfo` first). Vol3 figures it out for you. Common hunts: a suspicious process, its command line, a file it touched, or a password in `cmdscan`/`consoles`.

---

## Disk images & file carving

Recover deleted or embedded files from raw data.

```bash
binwalk -e image.dd          # extract embedded files (first thing to try)
foremost -i image.dd -o out/ # carve by file signature
scalpel -o out/ image.dd     # same idea, configurable
photorec image.dd            # interactive recovery (deleted files)
testdisk image.dd            # recover partitions / undelete
mmls image.dd                # partition layout (Sleuth Kit)
fls -r image.dd              # list files incl. deleted (Sleuth Kit)
```
**Autopsy** is the GUI front-end for Sleuth Kit if you want to click through a disk image.

---

## Password-protected files

```bash
# ZIP
zip2john secret.zip > hash.txt && john --wordlist=rockyou.txt hash.txt
fcrackzip -u -D -p rockyou.txt secret.zip

# PDF
pdfcrack -f secret.pdf -w rockyou.txt
# or: pdf2john secret.pdf > hash && john hash

# Office docs
office2john secret.docx > hash && john hash

# any steghide-protected image
stegseek image.jpg rockyou.txt
```

---

## Documents & archives

```bash
# PDFs — hidden objects, javascript, embedded files
pdfid file.pdf           # quick flags (JS? embedded files?)
pdf-parser file.pdf      # dig into objects
# Office macros (maldocs)
olevba file.docm         # extract/analyse VBA macros
oledump.py file.doc      # stream-level look
# Git repos — history is a goldmine
git log --all            # old commits often contain the flag/creds
git show <commit>
```

---

## Things people miss (checklist)

- [ ] **Run `strings` with different encodings** (`-e l`, `-e b`) — misses flags otherwise
- [ ] **Check EVERY file's metadata** with exiftool, not just images
- [ ] **A file inside a file** — always `binwalk`; a ZIP appended to a JPG is the oldest trick
- [ ] **Spectrogram** on any audio file before anything else
- [ ] **Follow TCP Stream** in Wireshark — don't scroll packets by hand
- [ ] **Wrong magic bytes** — a renamed/corrupted header is intentional
- [ ] **CyberChef "Magic"** op — auto-detects layered encodings
- [ ] **Vol2 profile** — `imageinfo` before any other plugin
- [ ] **QR codes / barcodes** in images (`zbarimg file.png`)
- [ ] **Git history** (`git log --all`) if you're handed a repo
- [ ] **Zero-width / whitespace** stego in text that looks empty
- [ ] **USB HID** packets in a PCAP = someone's keystrokes, reconstructable
- [ ] **Timestamps** — a file's mtime or an EXIF date can *be* the answer

### The go-to toolbox
`file` · `strings` · `exiftool` · `binwalk` · `xxd`/`hexedit` · **CyberChef** · `zsteg` · `steghide`/`stegseek` · `stegsolve` · **Audacity** · **Wireshark**/`tshark` · **Volatility** · `foremost`/`photorec` · `zip2john`/`john` · `zbarimg`

Most of these are on Kali already; the rest are a quick `apt install` or a GitHub clone.
