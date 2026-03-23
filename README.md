# Viking K-1900D-IP Phone Configuration (No Windows Required)

![Viking K-1900D-IP](phone.jpg)

Reverse-engineered protocol for configuring Viking K-1900D-IP VoIP phones entirely from Mac/Linux, bypassing the Windows-only Viking IP Programming software.

## What this is

The Viking K-1900D-IP is a rugged PoE VoIP hotline phone that officially requires a proprietary Windows application for configuration. This repo contains a fully reverse-engineered protocol reference and a [Claude Code](https://claude.ai/code) skill file that can configure the phone from any OS.

## What was reverse-engineered

- **Text protocol** on TCP port 107 (Arcturus Socket Daemon 2.0) -- 90+ two-letter registers for reading/writing SIP, network, audio, and phone settings
- **Binary flash write protocol** (`TS` command) -- the mechanism for persistent writes to flash memory, including checksum algorithm (`addr + data + checksum = 0x195 mod 256`)
- **Save + reboot sequence** (`CE` / `GB=40` / `ME=1` / `MR=1`) -- commits config and reboots the phone
- **Full 256-byte flash memory map** -- addresses for SIP server, phone numbers, security code, firmware ID
- **Bootstrap procedure** -- configuring a factory-fresh phone (SA=0) without Windows by writing directly to flash

## Usage

Copy `viking-phone.md` to `.claude/commands/` in any project:

```
mkdir -p .claude/commands
cp viking-phone.md .claude/commands/
```

Then use the `/viking-phone` slash command:

```
/viking-phone set SIP server to myphone.sip.twilio.com
/viking-phone read current registration status
/viking-phone factory reset the phone
/viking-phone bootstrap from factory reset with server X, user Y, password Z
```

## Files

- `viking-phone.md` -- Claude Code skill file with complete protocol reference and configuration procedures
- `viking-credentials.json` -- (create your own) device-specific credentials, gitignored

## Quick start without Claude Code

Connect to the phone and read a register:

```bash
printf 'SR\r\n' | nc -w 2 <phone-ip> 107
```

Write a setting and save:

```python
import socket, time

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect(("<phone-ip>", 107))
s.recv(4096)

s.sendall(b'UR=my.sip.server.com\r\n')
s.recv(4096)

for cmd in ['CE', 'GB=40', 'ME=1', 'MR=1']:
    s.sendall(f'{cmd}\r\n'.encode())
    time.sleep(0.3)
    s.recv(4096)

s.close()  # phone reboots with new config
```

See `viking-phone.md` for the full protocol reference, register list, flash address map, and bootstrap procedure.
