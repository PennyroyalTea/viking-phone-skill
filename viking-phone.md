# Viking K-1900D-IP Phone Configuration

Configure the Viking K-1900D-IP VoIP phone via its proprietary Arcturus Socket Daemon protocol on TCP port 107. No Windows software needed.

Reverse-engineered 2026-03-20.

## User prompt
$ARGUMENTS

## Instructions

Before executing any commands, ask the user for the following if not provided:
- **phone_ip**: IP address of the Viking phone on the local network
- **sip_server**: SIP registrar server (e.g. `myphone.sip.us1.twilio.com`)
- **sip_auth_id**: SIP digest auth username
- **sip_password**: SIP password
- **sip_domain**: SIP domain for the From URI
- **sip_outbound_proxy**: SIP outbound proxy (often same as sip_server)
- **caller_id**: Caller ID / phone number shown on outbound calls
- **phone_number**: Number the phone auto-dials when handset is picked up
- **device_auth_prefix**: 7-byte hex string for flash writes (see "Device Auth Prefix" section)

If `viking-credentials.json` exists in the project root, read values from there instead of asking.

To discover the phone on the network: `nmap -Pn -p 107 <subnet>/24` -- look for port 107 open.

## Device Info

- Device: Viking K-1900D-IP PoE VoIP Phone
- Firmware: Arcturus Socket Daemon 2.0 (Mbarx platform by Arcturus Networks)
- Processor: NXP Kinetis MK64 (ARM Cortex-M4)
- Audio Codec: SGTL5000
- MAC Prefix: 18:E8:0F (Viking Electronics)
- Default Security Code: 845464 (spells V-I-K-I-N-G on phone keypad)

## Protocol Overview

Transport: TCP port 107 (exclusive -- only one client at a time)

### Text Protocol (Layer 1 -- RAM)

```
Read:   XX\r\n          -> XX[value]
Write:  XX=value\r\n    -> XX[value]  (RAM only, volatile)
Error:                  -> ER[input]
Quit:   Q\r\n           -> GOODBYE
Locked:                 -> Busy Here: <ip> logged in
```

Banner sent on every new connection:
```
NA[OFF|ON]
+ - - - - - - - - - - - - - - +
| Arcturus Socket Daemon 2.0  |
+ - - - - - - - - - - - - - - +
BUILD:[R8.44.2236] USECASE:[VIK02] CODEC:[SGTL5000 0xA011]
HW_DEV_TYPE:[0x0102FFFFFFFFFFFF] SW_DEV_TYPE:[0x90014]
Date: 1970-01-01 00:XX:XX
```

### Binary Flash Protocol (Layer 2 -- persistent)

The `TS` command reads/writes directly to flash memory.

```
Write: TS A <prefix_write> <addr> <data> <checksum> \x20
Read:  TS 9 <prefix_read> <addr> <checksum>
```

- `prefix_write`: device_auth_prefix with first byte replaced by 0xa7
- `prefix_read`: device_auth_prefix with first byte replaced by 0xa6
- Write checksum: `(0x195 - address - data_byte) & 0xFF`
- Read checksum: `(0x9e - address) & 0xFF`
- Write confirms with: `TS[OK]` then `TE[OK]` then `ND[S 1 U]`
- Read returns: `TS[OK]` then `TE[OK]` then `ND[S 2 Y<byte>]`

### Save + Reboot Sequence

Required after writes to persist and apply:
```
CE    -> CE[OK]   (config commit)
GB=40 -> GB[OK]   (flash block save)
ME=1  -> ME[OK]   (memory enable)
MR=1  -> MR[OK]   (reboot)
```

### Two-Layer Architecture

**Layer 1** -- Text commands: read/write settings in RAM. Volatile. SIP stack does not pick up runtime changes.

**Layer 2** -- Binary flash protocol (`TS`): reads/writes flash memory directly. Persistent. SIP stack reads from flash at boot.

**Key insight**: Once the phone has been bootstrapped at least once (SA=1), text command writes followed by CE/GB=40/ME=1/MR=1 WILL persist to flash. No binary flash writes needed for subsequent changes.

For a factory-fresh phone (SA=0), the binary flash write protocol must be used once to write the SIP server to flash address 0x3c, which activates the SIP stack.

## Register Reference

### SIP / User Settings (U*)

| Cmd | Default | Writable | Purpose |
|-----|---------|----------|---------|
| UA | 0 | No | SIP account active (0=off, 1=on) |
| UB | 1 | Yes | Unknown flag |
| UC | (empty) | Yes | Caller ID / From URI user part |
| UD | (empty) | Yes | SIP domain (From URI domain part) |
| UK | 0 | Yes | Unknown flag |
| UL | 13C4 (5060) | ? | SIP Port |
| UM | 0 | No | Unknown status |
| UP | (empty) | Yes | SIP Password |
| UR | (empty) | Yes | SIP Registrar server |
| UT | 708 (1800) | ? | Registration timeout (seconds) |
| UU | (empty) | Yes | SIP Auth ID (digest auth username) |
| UX | (empty) | Yes | SIP Outbound Proxy |
| UZ | 14 (20) | No | Keepalive interval |
| UG0-UG9 | (empty) | ? | Speed dial slots (indexed) |

### SIP Status (S*) -- read-only

| Cmd | Values | Purpose |
|-----|--------|---------|
| SA | 0, 1 | SIP account enabled |
| SC | NOT_CONNECTED, CONNECTED | SIP connection status |
| SG | (empty), server:port | SIP server (auto-derived) |
| SP | RXPG: DISABLED | Paging status |
| SR | NOT_REGISTERED, REGISTERED ... | SIP registration (includes error codes) |

### Network (W*)

| Cmd | Default | Writable | Purpose |
|-----|---------|----------|---------|
| WA | (DHCP) | ? | IP Address |
| WB | 255.255.255.0 | ? | Subnet Mask |
| WC | (gateway) | ? | Gateway |
| WD | (empty) | Yes | DNS / Domain |
| WE | (gateway) | ? | DNS Server |
| WF | 2 | Yes (1-2) | Network mode (2=DHCP?) |
| WG | 192.168.154.100 | ? | Static IP |
| WH | 1 | ? | Unknown flag |
| WI | 192.168.154.1 | ? | Static Gateway |
| WK | 255.255.255.0 | ? | Static Subnet |
| WL | 10.181.0.1 | ? | Unknown address |
| WM | (MAC) | No | MAC Address |
| WP | A (10) | ? | Unknown |
| WR | 0 | Yes (0-1) | Unknown flag |
| WT | 2.viking.pool.ntp.org | Yes | NTP Server |

### Device Info (M*)

| Cmd | Default | Writable | Purpose |
|-----|---------|----------|---------|
| MA | (date) | ? | Date/Time (from boot) |
| MB | R8.44.2236 | No | Firmware Build |
| MC | SGTL5000 0xA011 | No | Audio Codec |
| ME | (action) | Yes | Memory Enable (part of save sequence) |
| MK | 1 | No | Unknown flag |
| MM | 5A | Yes | Security code register (DO NOT CHANGE) |
| MN | VIKING_MK64_Vik02 | Yes | Device Name |
| MP | mbarxasd | ? | Platform ID |
| MR | (action) | Yes | REBOOT (MR=1) |
| MX | (full desc) | No | Full device description |

### Audio / Volume (V*)

| Cmd | Default | Purpose |
|-----|---------|---------|
| VA | 0 | Volume A |
| VB | 0 | Volume B |
| VC | 0 | Volume C |
| VF | 3 | Volume F |
| VG | 5 | Speaker volume (0-F hex) |
| VH | F (15) | Handset volume (0-F hex) |

### Config / Control

| Cmd | Response | Purpose |
|-----|----------|---------|
| CE | CE[OK] | Config commit |
| CS | CS[OK] | Config save |
| CU | CU[OK] | Config update |
| GB | GB[OK] (=40) | Flash block save |

### Feature Flags (X*)

| Cmd | Default | Purpose |
|-----|---------|---------|
| XA-XF | various | Unknown flags |
| XV | G711u,G711a,G722 | Supported audio codecs (read-only) |

### Paging (P*)

| Cmd | Default | Purpose |
|-----|---------|---------|
| PA | 239.254.65.2 | Paging multicast address |
| PD | 2 | Paging mode |
| PP | 13C6 (5062) | Paging port |

### Other

| Cmd | Default | Purpose |
|-----|---------|---------|
| BA | (empty) | Auto-dial number (writable) |
| BR | 115200 | Serial baud rate |
| FH | 1 | Unknown flag |
| GA | 00000024 | Memory address pointer |
| IC0-IC5 | various | Codec registers (indexed) |
| TQ | 1 | Write mode flag |

### Async Notifications (unsolicited)

| Pattern | Purpose |
|---------|---------|
| NR[REGISTERED ...] | Registration status change |
| NR[NOT_REGISTERED ...] | Registration failure |
| NC[OUTGOING_CALL +number] | Call initiated |
| NC[CALL_FAILED ...] | Call failed |

## Flash Address Map

256-byte primary region:

```
0x0e-0x13  Security code (6 ASCII digits, default "845464")
0x3c-0x5b  SIP Server/Registrar (32 bytes, null-terminated)
0x5c-0x7b  Reserved (0xFF when empty)
0x7c-0x8f  Phone number 1 - auto-dial (20 bytes, null-terminated)
0x90-0xa3  Phone number 2 (20 bytes, 0xFF = empty)
0xa4-0xb7  Phone number 3 (20 bytes, 0xFF = empty)
0xb8-0xcb  Phone number 4 (20 bytes, 0xFF = empty)
0xcf-0xfe  Firmware ID (read-only)
```

SIP credentials (UC, UD, UU, UP, UX) are stored in a separate region
managed by the CE/GB/ME/MR save sequence.

## Operations

### Full setup from factory reset (SA=0)

This is the only procedure needed. It handles both flash bootstrap and
SIP credential configuration in one session. Works from any OS with Python.

```python
import socket, time

def flash_write_string(sock, prefix, start_addr, value, max_len):
    padded = value.encode('ascii') + b'\x00' * (max_len - len(value))
    for i in range(min(len(padded), max_len)):
        addr = start_addr + i
        data = padded[i]
        chk = (0x195 - addr - data) & 0xFF
        cmd = b'TS A ' + prefix + bytes([addr, data, chk, 0x20]) + b'\n'
        sock.sendall(cmd)
        time.sleep(0.05)
        sock.recv(4096)

phone_ip = "<phone_ip>"
sip_server = "<sip_server>"
sip_auth_id = "<sip_auth_id>"
sip_password = "<sip_password>"
sip_domain = "<sip_domain>"
sip_outbound_proxy = "<sip_outbound_proxy>"
caller_id = "<caller_id>"
phone_number = "<phone_number>"
device_auth_prefix_hex = "<device_auth_prefix>"  # 14-char hex string

write_prefix = b'\xa7' + bytes.fromhex(device_auth_prefix_hex[2:])

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.settimeout(5)
s.connect((phone_ip, 107))
time.sleep(0.5)
s.recv(4096)  # banner

# Step 1: Flash write SIP server at 0x3c (activates SA=1 on reboot)
flash_write_string(s, write_prefix, 0x3c, sip_server, 32)

# Step 2: Flash write phone number at 0x7c
flash_write_string(s, write_prefix, 0x7c, phone_number, 20)

# Step 3: Text commands for SIP credentials
for cmd in [f'UC={caller_id}', f'UD={sip_domain}', f'UU={sip_auth_id}',
            f'UP={sip_password}', f'UR={sip_server}',
            f'UX={sip_outbound_proxy}']:
    s.sendall(f'{cmd}\r\n'.encode())
    time.sleep(0.1)
    s.recv(4096)

# Step 4: Save + reboot
for cmd in ['CE', 'GB=40', 'ME=1', 'MR=1']:
    s.sendall(f'{cmd}\r\n'.encode())
    time.sleep(0.3)
    s.recv(4096)

s.close()  # Phone reboots fully configured
```

### Changing settings (after initial setup, SA=1)

Once bootstrapped, text commands + save sequence is sufficient:

```python
import socket, time

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.settimeout(5)
s.connect(("<phone_ip>", 107))
time.sleep(0.5)
s.recv(4096)

# Write whatever settings need changing
for cmd in ['UC=<caller_id>', 'UD=<sip_domain>', 'UU=<sip_auth_id>',
            'UP=<sip_password>', 'UR=<sip_server>',
            'UX=<sip_outbound_proxy>']:
    s.sendall(f'{cmd}\r\n'.encode())
    time.sleep(0.1)
    s.recv(4096)

# Save + reboot
for cmd in ['CE', 'GB=40', 'ME=1', 'MR=1']:
    s.sendall(f'{cmd}\r\n'.encode())
    time.sleep(0.3)
    s.recv(4096)

s.close()
```

### Factory reset (erase config)

```python
import socket, time

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.settimeout(5)
s.connect(("<phone_ip>", 107))
time.sleep(0.5)
s.recv(4096)

prefix = b'\xa7' + bytes.fromhex("<device_auth_prefix>"[2:])

# Erase SIP server and phone numbers
for addr in list(range(0x3c, 0x5c)) + list(range(0x7c, 0x90)):
    chk = (0x195 - addr) & 0xFF
    cmd = b'TS A ' + prefix + bytes([addr, 0x00, chk, 0x20]) + b'\n'
    s.sendall(cmd)
    time.sleep(0.05)
    s.recv(4096)

# Clear text registers
for cmd in ['UC=', 'UD=', 'UU=', 'UP=', 'UR=', 'UX=']:
    s.sendall(f'{cmd}\r\n'.encode())
    time.sleep(0.1)
    s.recv(4096)

# Save + reboot
for cmd in ['CE', 'GB=40', 'ME=1', 'MR=1']:
    s.sendall(f'{cmd}\r\n'.encode())
    time.sleep(0.3)
    s.recv(4096)

s.close()
```

### Flash read (dump config)

```python
import socket, time, re

def flash_read(sock, prefix, addr):
    chk = (0x9e - addr) & 0xFF
    cmd = b'TS 9 ' + prefix + bytes([addr, chk]) + b'\n'
    sock.sendall(cmd)
    time.sleep(0.1)
    resp = sock.recv(4096)
    nd = re.search(r'4e445b53203220(?:59|56)([0-9a-f]{2})5d', resp.hex())
    return int(nd.group(1), 16) if nd else None

# read_prefix: device_auth_prefix with first byte set to 0xa6
```

## Device Auth Prefix

The 7-byte auth prefix is device-specific and constant per phone.
The first byte encodes the operation type:
- 0xa3 = keepalive
- 0xa5 = erase
- 0xa6 = read
- 0xa7 = write

The remaining 6 bytes are constant for the device. For the device family
tested, the constant bytes were `6d 65 68 9a 6c 6a` -- these may be the
same across all Viking K-1900D-IP phones with the same firmware, but this
is unconfirmed.

To discover a device's auth prefix, connect to port 107 and send a TS
read command using the known constant bytes. If the phone responds with
`TS[OK]`, the prefix is correct. If not, capture the prefix by observing
TS traffic (e.g. via a TCP proxy while running the Viking Windows software).
