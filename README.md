# OSRP: Open Slot Racing Protocol

Version 1.0, draft. This specification is licensed under
[CC BY 4.0](LICENSE); the [test vectors](test-vectors/) are dedicated to the
public domain under CC0 1.0, so that anyone may build devices and hosts that
speak OSRP.

OSRP is how a race management host (such as SlotPilot) talks to a track
controller ("device") whose firmware is open: an Arduino, an ESP32, an
RP2040, a Raspberry Pi on the network. One protocol covers analog and
digital tracks and every transport: USB or UART serial, TCP and Bluetooth LE
carry the same text lines.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in
RFC 2119.

## 1. Principles

- **The device reports what happens, stamped with its own clock.** On an
  analog track that is a debounced level change of an input pin; on a
  digital track a car recognised at a sensor. Laps, minimum lap times,
  refuelling, penalties and chaos are the host's business.
- **No lanes, no races.** OSRP knows pins, sensors and car ids. Which pin or
  car is which lane is the host's configuration.
- **Capabilities, not models.** The device says what it can do (section 6).
  The host uses only what is reported.
- **No pass gets lost.** Events carry sequence numbers; the host
  acknowledges them; the device keeps unacknowledged events in a buffer
  and sends them again when asked, or after a short break in the connection.
- **Safe state.** A device that hears nothing from the host for a while
  switches every output to its safe level and stops the cars (e.g. track
  power off); only the host switches them on again.
- **Readable.** Lines are short ASCII text that a person can read and type
  in a serial terminal.

## 2. Lines

A line is ASCII text ending in `\n` (a `\r` before it is ignored), at most
255 bytes long without the line end; a longer line is dropped, as one with
a wrong checksum. Text in double quotes MAY be UTF-8.

```
C<n> <WORD> [<argument> …] [<key>=<value> …] [*<CRC>]
R<n> <WORD> [<argument> …] [<key>=<value> …] [*<CRC>]
E<s> <WORD> [<argument> …] [<key>=<value> …] [*<CRC>]
A<s> [*<CRC>]
N<s> [*<CRC>]
T <time> [*<CRC>]
L <level> "<text>" [*<CRC>]
```

Fields are separated by one space. A field is a token (printable ASCII but
space, `"` and `*`), a quoted string (`"…"`, with `\"` and `\\` as the only
escapes), or a token ending in `=` followed at once by a quoted string
(`name="Basement"`, which reads as `name=Basement`; `name=` and `name=""`
read the same).

| Kind | Direction | Meaning |
| --- | --- | --- |
| `C<n>` | host → device | Command number `n` (1–65535, then 1 again). |
| `R<n>` | device → host | Response to command `n`: zero or more data lines `R<n> <WORD> …`, then exactly one final line `R<n> OK …` or `R<n> ERR <code> ["text"] …`. |
| `E<s>` | device → host | Event with sequence number `s` (1 to 2³²−1, counting from 1 at every start of the device; a device that has given 2³²−1 restarts, as after `RESTART`, before it gives another). Buffered until acknowledged. |
| `A<s>` | host → device | Acknowledges every event up to and including `s`. No response. |
| `N<s>` | host → device | Asks to send the events again from `s` on (a gap or a corrupt line). No response. |
| `T` | device → host | Tick: `T <time>`, the device clock now. Not numbered, not buffered. |
| `L` | device → host | Log line: `L <level> "text"` with `level` one of `error`, `warn`, `info`, `debug`. Not numbered, not buffered; for diagnosis only. |

**Checksum.** A line ends in a space, `*` and four upper-case hex digits:
CRC-16/CCITT-FALSE (polynomial 0x1021, initial value 0xFFFF, no reflection,
no final XOR; the check value of `123456789` is `29B1`) over every byte
before that space. Hosts and devices MUST send it. A device MUST accept a
line without a checksum too (so people can type commands), until the host
has sent a line with a right checksum on the connection, a `HELLO` included:
from then on it drops lines without one there, but `HELLO` and `INFO`. A
valid `HELLO` begins the connection afresh (section 4.1): after one with a
checksum, lines without one are dropped at once; after one without, they are
taken again until the next line with a checksum. (A `HELLO … resume=` cut
short reads as a plain `HELLO`, which the device refuses with `held` while
the session exists, section 4.1.) A host MUST drop a line from the device
without a checksum. So a line cut short never reads as a shorter command. A
line with a wrong checksum, also one in lower case or of another length,
MUST be dropped.

**Values.**

- *Times* are whole microseconds of the device clock since the device
  started, as unsigned decimal numbers up to 2⁶⁴−1. The clock MUST NOT run
  backwards while the device runs. A device whose counter is narrower MUST
  extend it.
- *Pins* are numbered 1–128. The device chooses the numbers and gives each
  pin a label for people (e.g. `GPIO4`, `D22`). On an ESP32 the pin number
  SHOULD be the GPIO number (GPIO0, which has none, takes a number that no
  other pin has; its label still says `GPIO0`). Pins that are not the
  chip's own, e.g. the outputs of an I/O expander, take numbers that none
  of the chip's pins has.
- *Levels* are `H` and `L`, the electrical level. Which level means "active"
  is the host's configuration.
- A *valid line* is one the receiver can read (section 2: length, fields,
  checksum where it is required) on the active connection, whatever the
  answer: carried out, refused or a command sent again. From the host only
  `C`, `A` and `N` lines are valid: a device drops a line of its own kinds
  (`R`, `E`, `T`, `L`) from the host without an answer, e.g. a terminal
  echoing what the device sent. Likewise a host drops `C`, `A` and `N`
  lines from the device. A *line that counts* is a valid line from the
  host other than `INFO` and a `HELLO` the device does not answer `OK`; a
  valid `HELLO` counts as a line on the connection it makes active. Only
  lines that count feed the watchdog (section 4.6), keep the session from
  expiring and change what a resume keeps (section 4.1). `INFO` and a
  refused `HELLO`, which any program on the same serial link may send,
  count for nothing but their answer, so they can keep neither the track
  powered nor a session alive. Other lines, also those of a device's kind
  from the host, are dropped and count for nothing. (A *valid `HELLO`* is
  one the device answers `OK`, on any connection.)
- *Numbers* are decimal without leading zeros (and without `+`, or `-` but
  where a value can be negative, never `-0`). A pin number outside 1–128
  is `bad_args`; one the device does not have, `no_such_pin`.
- *Hex* digits the device sends are upper case; for those a host sends
  (keys, hashes, proofs) a device MUST take either case.

**Compatibility.** Unknown `key=value` fields after a line's arguments MUST
be ignored, except in configuration lines (section 4.3). Arguments are
never ignored, even where they look like `key=value` (`OUT 5=H`,
`SET brightness=80`, Base64 ending in `=`); a command whose arguments or
required fields are missing or malformed, or out of their range (e.g.
`START` without `from=`, or `from=0`), is answered `ERR bad_args`. An
unknown command, also `CFG` with an unknown word after it, MUST be answered
with `ERR unknown_command`; a command of a capability the device does not
have (section 6), with `ERR unsupported`. A host MUST acknowledge unknown
events and otherwise ignore them, and ignores data lines with a word it
does not know, pin capabilities it does not know and lines it cannot read.
Within one major version, minor versions only add.

**Repetition.** A host sends a command only after the final response to the
one before (`UPDATE DATA`, and commands while `UPDATE END` or `APPLY`
checks the image, excepted, section 8); `T`, `L` and `E` lines may come
between the lines of a response. While a host waits for the final
response to a command, it MAY send the command again with the same number
(e.g. to send a line every second, section 4.6), and SHOULD do so once 1 s
has passed since the last line it got for the command, or since sending it.
It ignores lines for a command whose final response it has. The device keeps
the response to the last command of the connection: a command with the same
number as that one is not carried out a second time but answered with the
same lines, or, for a command that changes nothing (`INFO`, `CAPS`, `PINS`,
`IO`, `SETTINGS`, `PING`, `TIME`), with lines made afresh. Until the device
has sent the final line of a command, the same number again is dropped.
`HELLO` is not kept as the last command: each one is checked anew, but for a
`HELLO` sent again (section 4.1); a valid `HELLO` leaves no last command, a
refused one leaves the last command as it was (and is no line that counts,
see Values above), and a new connection starts with none. A command sent
again with a new number is carried out again, which is harmless for commands
that set a state (`OUT`, `CFG IN`) but not for others (`CFG BEGIN`,
`RESTART`).

**Order.** The response to a command comes before any event the command
causes (e.g. the `LINK released` events of `RELEASE`).

**Error codes:** `auth_required`, `auth_failed`, `bad_args`,
`unknown_command`, `unsupported` (a capability missing, or in `HELLO` a
major version the device does not speak), `no_such_pin`, `pin_cannot` (the
pin cannot do that), `pin_in_use`, `not_configured`, `busy` (not now, e.g.
`AUTH` right after a failed proof, section 7.1, or `UPDATE` while an image
is checked, section 8), `too_long` (over a limit: a name, a value, an
image, the links of a configuration), `storage`, `update_failed`,
`no_such_setting`, `no_session` (section 4.1), `held` (a session exists,
section 4.1), `insecure_link` (not on this transport, sections 7.2 and
7.3), `internal`.
Where more than one applies and this specification gives no order, the
device answers the first of: `unknown_command`, `unsupported`,
`not_configured` (a command out of its order), `bad_args` (also for a
malformed `proof` or `resume`), `insecure_link`, `auth_required`,
`auth_failed`, then the others.

## 3. Transports

| Transport | Details |
| --- | --- |
| **Serial** (USB CDC-ACM or UART) | UART at 115200 baud, 8N1, unless configured otherwise; USB CDC ignores the baud rate. OSRP has no USB vendor or product id of its own: the host opens the port it is told to and recognises the device by `INFO`. The host SHOULD keep DTR and RTS deasserted, since many development boards restart when they change. Lines that are not OSRP (boot messages) are dropped by their format or checksum. |
| **TCP** | Port 7350. The device takes a new connection while it has others, at least two at once; without room for another it closes the oldest one that is not active (below), so that connections without the session never keep its host from resuming it. Devices announce themselves by mDNS (section 3.1). |
| **Bluetooth LE** | A service with two characteristics that carry a byte stream, on an encrypted link with a bonded host (section 3.2). |

A device serves one host at a time, whatever the transport: the host that
holds its *session* (section 4.1). There is one session at a time, and no
host ever takes a device from the host that holds it: while a session
exists, the device refuses every `HELLO` that would begin another with
`ERR held`, on every connection, the active one too. A session ends only by
`BYE` (section 4.7), by a restart of the device, or when it expires, 60 s
after the last line of its host that counts (sections 2 and 4.1); the
device is then free, and the next valid `HELLO` begins a new session.

The connection of the session's host is the *active* one. A valid `HELLO`
(section 4.1) makes its connection the active one, beginning the session
there or resuming it there (`resume=`), and the connection active before, if
it is another one, ends: the device closes a TCP connection and disconnects
a Bluetooth LE link; a serial link stays open but is no longer active. A
connection is no longer active either after `BYE`, when the session expires,
or when it breaks; a break does not end the session, so that its host can
resume it. On a connection that is not active, the device answers only
`HELLO` and `INFO` and drops every other line unanswered; it sends ticks,
log lines and events only on the active connection.

So a device may have several connections at once, but only one session:
any connection may ask `INFO` at any time, which disturbs no race (a host
that only looks for devices, or checks which device it reached, asks
`INFO`), and a host whose connection broke before the device noticed
resumes its session on a new one at once, without waiting for the old one
to time out. A host that gets `ERR held` tells people that the device is
held, and MAY greet it again later, e.g. once `INFO` reports it free
(`held=0`, section 4.1); neither `INFO` nor a refused `HELLO` keeps the
session alive (section 2), so asking does not hold the device for its old
host, also on a serial link the old host left. No host can stop a race by
greeting the device; what a stranger can still do is in section 7.

A device MAY switch off its other transports while a session runs (e.g.
its radios while a host is connected over USB) and switch them on again
after the session ends, at once or after a while (e.g. so that the same
host can come back). Its host can then resume its session only on the
transports still open, and a host MUST expect that a device held by a
session, or just freed, cannot be reached on every transport.

The device's advertised name, on every transport that has one, is
`OSRP <name>` with the device's `name` (section 4.1), or `OSRP <uid>` while
it has none. A host MUST NOT identify a device by this name, only by its
`uid`.

### 3.1 Discovery by mDNS

A device that listens on TCP MUST announce itself by multicast DNS
(RFC 6762) with DNS-based service discovery (RFC 6763), so that hosts find
it on the local network without an address typed in:

- Service type `_osrp._tcp`, on the port it listens on (7350 unless
  configured otherwise).
- Instance name: the advertised name (section 3), `OSRP <name>` or
  `OSRP <uid>`, cut to 63 bytes at a UTF-8 character boundary; host name
  `osrp-<uid>.local` (uid in lower case).
- TXT record, with the same values as `HELLO`: `proto` (e.g. `1.0`), `uid`,
  `board`, `fw`, and `name` if set. Keys that a host does not know are
  ignored; a host MUST NOT rely on the TXT record alone, but checks `INFO`
  after connecting.
- The device updates the record when its name or firmware changes.

A host SHOULD browse for `_osrp._tcp` to offer the devices found, and
SHOULD remember a device by its `uid`, not by its address, so that a new
address from DHCP does no harm. mDNS stays in the local network; nothing
reaches the internet.

### 3.2 Bluetooth LE

The device is a GATT server (peripheral) with the OSRP service and two
characteristics:

| | UUID |
| --- | --- |
| Service | `e851b854-500b-458e-b8c2-f2f49bc8574d` |
| To the device (write without response) | `9c590e76-ae06-46bb-93cc-816239508219` |
| From the device (notify) | `c8fb700f-9b9b-4979-a065-a26059653a9d` |

- **Advertising.** The device MUST advertise the service UUID in its
  advertising data (as a list of 128-bit service UUIDs), so that hosts can
  scan for it. Its scan response MUST begin with service data for that
  UUID (AD type `0x21`): the UUID, a byte `0x01` for this layout, then the
  bytes of the `uid` (its hex digits read as bytes), e.g. for
  `7C1F0A93D2E4` the AD bytes `18 21`, the UUID in little-endian order,
  `01 7C 1F 0A 93 D2 E4`. The advertised name (section 3) follows it if
  room is left, cut at a UTF-8 character boundary so that the scan
  response fits in its 31 bytes (as Shortened Local Name if cut, else as
  Complete Local Name). A 128-bit UUID costs 16 of the 31 bytes, so
  little of the name fits; hosts show the name from `INFO` once
  connected. Service data needs no identifier of a company, which OSRP
  does not have.
- **Byte stream.** Both characteristics carry a byte stream of lines. Each
  write and each notification carries at most the negotiated ATT_MTU minus
  3 bytes. Where a piece ends means nothing: a line may span several pieces
  and a piece may hold several lines; the receiver joins the bytes and
  splits them at `\n`.
- **Encryption.** Both characteristics require an encrypted link, so the
  host pairs with the device once and bonds. A host SHOULD subscribe to
  notifications right after connecting, which starts pairing or
  encryption; the device SHOULD ask for security as soon as a link is
  made.
- **When a connection begins.** A Bluetooth LE link counts as an OSRP
  connection (section 3) once the host has subscribed to notifications on
  an encrypted link; like every connection, it becomes active only with
  `HELLO`. The device drops what is written before that. It SHOULD
  disconnect a link that has not subscribed on an encrypted link within
  5 s, or within 30 s while the pairing window is open.
- **More than one link.** A device SHOULD take a second link while one is
  connected, so that a host can ask `INFO` while another holds the device,
  and a host can resume its session before the device notices that its
  link broke.
  Outside the pairing window it disconnects a link from a central it has
  no bond with as soon as it finds that out (e.g. when pairing is refused),
  so that a stranger cannot keep its links busy.
- **Pairing.** The device takes a new bond only while it has none, or
  within a pairing window of at most 2 minutes opened by an action at the
  device itself (e.g. a short press on a button). Bonds are cleared only at
  the device (e.g. by holding a button); the firmware documents both. A
  host whose bond the device has cleared has to remove its own bond too
  before it can pair again.
- **Finding a device.** Hosts find devices by scanning for the service
  UUID, tell them apart by the `uid` in the scan response, and check it
  with `INFO` once connected. A device does not report
  in `CAPS`, in its mDNS record or in `HELLO` that it speaks Bluetooth LE,
  nor its Bluetooth address, which may change with Bluetooth privacy.

## 4. Session

### 4.1 Hello

The host begins a session with `HELLO <major>`, with the highest major
version it speaks, and continues it after a break with
`HELLO <major> resume=<session>` (below). A valid `HELLO`, one the device
answers `OK`, makes its connection the active one (section 3) and begins it
afresh, on every transport: no events until the next `START`, and it drops
the last command kept for repetition (section 2), what `CFG` and `SET`
collect (sections 4.3 and 4.8), a nonce given (section 7.1) and an update
under way (section 8). On a serial link, where the device cannot tell one
host program from the next, this is the only beginning a connection has.
The device MUST NOT send events before `START`; it MAY send `T` and `L`
lines at any time on the active connection.

```
C1 HELLO 1
R1 OK proto=1.0 fw=0.1.0 board=esp32-s3 uid=7C1F0A93D2E4 name="Basement" boot=5D21A7F0 cfg=024A23FEB0AF9C01 last=1 conn=1 session=3B9F0C21D4E87A65 safe=1 auth=hmac
```

| Field | Meaning |
| --- | --- |
| `proto` | The device's protocol version, `major.minor`. A device that does not speak the host's major answers `ERR unsupported proto=<its version>`. |
| `fw`, `board` | Firmware version and board, for people: tokens of at most 16 bytes. |
| `uid` | A fixed id of this device (e.g. from the chip): 2–16 upper-case hex digits, an even number of them. |
| `name` | A name people gave it (`NAME`, below), else empty. |
| `boot` | A random id of this start of the device, 8 upper-case hex digits. A changed `boot` means the device restarted: its clock and buffer are new. |
| `cfg` | The configuration in force (section 4.3): 16 upper-case hex digits, or `none`. |
| `last` | The last event sequence number given. |
| `conn` | The number of valid `HELLO`s since the device started, resumes included, from 1 (after 2³²−1 comes 1 again); a `HELLO` sent again (below) counts none. A host whose `conn` went up by more than one since its own `HELLO` before knows that the session was resumed or a new one begun in between. |
| `session` | The id of the session, 16 upper-case hex digits from a cryptographic random source: a new one with every valid `HELLO` but one sent again, also with every resume (below). The host keeps the last one it got, to resume. |
| `safe` | `1` while the device is in the safe state (section 4.6), for every part of it, else `0`. |
| `trial` | Only with the capability `update`, and then always: `1` while the firmware running was applied by `UPDATE APPLY` and is on trial, so that a restart now would start the firmware before it; else `0` (section 8). |
| `auth` | The authentication methods the device offers, e.g. `hmac` (section 7); missing for none. |

The device sends the fields in the order of this table; the response MUST
fit in 255 bytes (with these limits it takes at most 246). A device without
a session is in the safe state (section 4.6), so a new session begins in it:
the response to a `HELLO` without `resume=` says `safe=1`. A `HELLO` *sent
again* is the same line as a valid `HELLO` before it, byte for byte but for
the checksum, on the connection that `HELLO` made active and that still is,
with no other line that counts on it and no valid `HELLO` on any
connection since (section 2). It is answered with the same `session` and
`conn`, and `safe`, `last` and `trial` as they are now, and changes nothing
else (it is a line that counts all the same), also while the session it
began or resumed exists. Every other `HELLO` is checked as new, also one
after a refused `HELLO`.

**One session.** The device has at most one session. While it has one, it
answers a `HELLO` without `resume=` that is not sent again with
`ERR held`, on every connection, the active one too, and changes nothing:
like every `HELLO` the device does not answer `OK`, it is no line that
counts (section 2).
Without a session, a valid `HELLO` without `resume=` begins one. A session
ends only

- by `BYE` from its host (section 4.7),
- when the device restarts (power-up, `RESTART`, `UPDATE APPLY`,
  `BOOTLOADER`), or
- when it *expires*: 60 s after the last line that counts (section 2: a
  valid line from its host on the active connection but `INFO` and a
  refused `HELLO`, or the valid `HELLO` that began or resumed it), whether a
  connection is active or not; reaching 60 s exactly counts. The device then
  enters the safe state as on `BYE` (section 4.6) and its connection, if
  any, is no longer active.

After that the session cannot be resumed and the device is free. A host
that lost the response to its `HELLO` and cannot send it again (its
connection broke, or it is a new program on the same serial port) does not
know the session: it waits until the session expires, or has the device
restarted at the device.

`INFO` is answered on every connection, active or not (section 3), and
changes nothing:

```
C1 INFO
R1 OK proto=1.0 fw=0.1.0 board=esp32-s3 uid=7C1F0A93D2E4 name="Basement" boot=5D21A7F0 conn=1 safe=0 held=1
```

Its fields, in this order, mean what they mean in `HELLO` (`conn` is that
of the last valid `HELLO`, `0` before any); `held` is `1` while the device
has a session, whether a connection is active or not, so that a `HELLO`
without `resume=` would be refused with `held`, else `0`. A device with the
capability `update` adds `trial` after `held`, as it is at that moment
(section 8). A host treats a missing `trial` as `0`.

**Resuming.** `HELLO 1 resume=<session>` continues the host's own session
on the same connection or a new one, e.g. after a TCP or Bluetooth LE
connection broke before the device noticed, and gives the session a new
id. The device knows the session by its *current* id, the one its last
valid `HELLO` answered, and for a while by a *kept* id besides:

- A resume is valid if `<session>` is the current or the kept id (hex in
  either case). It makes its connection the active one (section 3)
  without the safe state (section 4.6): the outputs and the cars stay as
  they are.
- The device keeps at most one id besides the current one. A resume with
  the current id makes that id the kept one (forgetting any kept before)
  and gives a new current one; a resume with the kept id leaves it kept
  and gives a new current one (the current one before is forgotten). A
  `HELLO` without `resume=` that begins a session keeps none.
- The first line that counts after a resume (section 2), other than a
  valid resume (that one sent again, or another, each following the rules
  above), forgets the kept id: from then on only the current one resumes.
- Every valid resume makes its connection the active one and ends the one
  before, so of two resumes on two connections the one accepted last
  holds the session, and the id its response gives is the current one.
  A host sends one resume at a time.

Otherwise the device answers `ERR no_session` and changes nothing (a
refused `HELLO` is no line that counts): the session ended (by
`BYE`, a restart or expiry; another host may have begun one since), or the
id is no longer good. So a host whose response to a resume got lost sends it
again on the same connection; if that connection broke too, it resumes once
more with the same id on yet another one, and continues with the id that
resume answers. Why the id changes is said in section 7.3.

`NAME "<name>"` (capability `persist`) gives the device a name and stores
it: at most 32 bytes of UTF-8, without `"`, `\` and control characters
(else `bad_args`), `NAME ""` for none. It answers `OK`, `ERR too_long` for
a longer name, or `ERR storage` if storing fails. The advertised name
(section 3) follows it.

### 4.2 Capabilities and pins

```
C2 CAPS
R2 CAP io
R2 CAP persist
R2 CAP settings
R2 OK
C3 PINS
R3 PIN 4 GPIO4 in,out,pullup,pulldown
R3 PIN 5 GPIO5 in,out,pullup,pulldown
R3 PIN 46 GPIO46 in
R3 OK
```

`CAP <name> [key=value …]` names one capability; the device lists them in
the order of the table in section 6, others after. `PIN <id> <label> <caps>`
names one pin, `caps` a list of `in`, `out`, `pullup`, `pulldown` joined by
commas, in any order. Pins the device needs for itself (USB, radio, flash)
are not listed.

### 4.3 Configuration (capabilities `io`, `cars`, `halt`; `cars` and `halt` preliminary, section 5)

The configuration is taken as a whole: between `CFG BEGIN` and `CFG END` the
device collects it; `END` checks it and puts it in force. If anything is
wrong, the configuration before stays in force:

- Each configuration line (`CFG IN`, `OUT`, `LINK`, `WATCHDOG`, and
  `SENSOR`, preliminary, section 5) is answered at once, `OK` or `ERR` with
  what is wrong with that line alone (`bad_args`, also for a field the line
  does not define or a field given twice; `no_such_pin`, `pin_cannot`), or
  `too_long` for a link beyond the device's limit (below). A refused line
  spoils the collection: `CFG END` then answers `ERR` with the code of the
  first refused line.
- `CFG END` checks the lines together: a pin used as input and as output,
  or by two sensors, or by a sensor and as input or output, is
  `pin_in_use`; a link to a pin not configured as input or output is
  `not_configured`; a link whose `set` is not its output's `safe` level,
  and two links of one input to one output, are `bad_args`.
- `CFG END` without `CFG BEGIN`, and a configuration line outside one, is
  `not_configured`. A `CFG BEGIN` while collecting starts afresh. After
  `CFG END`, whatever it answers, nothing is being collected; a valid
  `HELLO`, `BYE`, the end of the connection and the end of the session
  drop what is collected too.
- A later `CFG WATCHDOG`, a later `CFG IN` for the same input, `CFG OUT`
  for the same output and `CFG SENSOR` (preliminary, section 5) for the same
  sensor replace an earlier one.

```
C4 CFG BEGIN
R4 OK
C5 CFG IN 4 pull=up debounce=500
R5 OK
C6 CFG IN 46 debounce=20000
R6 OK
C7 CFG OUT 5 init=H safe=L
R7 OK
C8 CFG WATCHDOG 2000
R8 OK
C9 CFG END save=1
R9 OK cfg=024A23FEB0AF9C01
```

- `CFG IN <pin> [pull=up|down|none] [debounce=<µs>]`: an input. Default
  `pull=none`, `debounce=0` (at most 1000000). The event carries the time of
  the *first* edge; it is sent once the new level has been stable for
  `debounce` µs. Shorter pulses are not reported.
- `CFG OUT <pin> [init=H|L] [safe=H|L]`: an output, set to `init` when the
  configuration comes into force (an output already configured with the same
  `safe` keeps its level and wanted level, section 4.5) and kept at `safe`
  in the safe state (section 4.6). Default `init=L`; `safe` defaults to
  `init`.
- `CFG LINK <input> <output> when=H|L set=H|L [mode=latch|follow]`: links a
  configured input to a configured output in the device (section 4.5); `set`
  is the output's `safe` level. Default `mode=latch`. An input may be linked
  to several outputs. Each `CFG LINK` adds a link. A device MUST take at
  least 64 links in one configuration and MAY take more; a `CFG LINK`
  beyond its limit is `too_long`. (Inputs and outputs need no such limit:
  a later line for the same pin replaces an earlier one.)
- `CFG WATCHDOG <ms>`: how long without a line that counts (section 2)
  before the safe state (section 4.6): from 1500 to 60000, so that it
  strikes no later than the session expires (section 4.1). Default 2000.
- `CFG END [save=1]`: puts it in force. With `save=1` (capability `persist`,
  else `unsupported`) the device also stores it and uses it after power-up,
  starting in the safe state (section 4.6); if storing fails, it answers
  `storage` and the configuration before stays in force.
- `CFG CLEAR`: no configuration, also none stored; it drops a collection
  under way and answers `OK`. Every pin then floats, as pins left out of a
  new configuration do and every pin does at power-up, so wiring SHOULD keep
  an output that floats safe (e.g. a resistor that holds a relay off).

`cfg` identifies the configuration in force: the first 16 hex digits, in
upper case, of the SHA-256 of its canonical form; `none` while there is no
configuration (at first, and after `CFG CLEAR`); an empty one has the
SHA-256 of no bytes. The canonical form has one line for each configuration
line in force, its words after `CFG` followed by `\n`:

- `IN` lines by ascending pin, then `OUT` lines by ascending pin, then
  `LINK` lines in the order sent, then `SENSOR` lines (preliminary,
  section 5) by ascending sensor, then the `WATCHDOG` line in force unless
  its time is the default.
- Each line has its arguments, then only the fields whose value is not the
  default, in the order of the definitions above. Numbers are decimal
  without leading zeros.

So the configuration above has the canonical form
`IN 4 pull=up debounce=500\nIN 46 debounce=20000\nOUT 5 init=H safe=L\n`
(`WATCHDOG 2000` is the default), and `CFG IN 4 pull=none` becomes `IN 4`.
A host that would send a configuration with the `cfg` the device reports
MAY skip sending it.

### 4.4 Events

```
C10 START from=2
R10 LEVEL 4 H
R10 LEVEL 46 H
R10 OK
E2 IN 4 L 18350211
E3 IN 4 H 18352874
A3
```

- `START from=<s>`: start sending events, the first being number `s`. The
  data lines give the reported (debounced) level of every configured input
  now, by ascending pin number; the final `OK` follows, then the events
  from `s` on. A new session starts at `last + 1` from `HELLO`; a session
  resumed after a break (below) starts after the last event the host took
  in. `START` acknowledges every event before `s`; an `s` beyond
  `last + 1` counts as `last + 1`, and an `s` whose event was acknowledged
  before counts as the first event not acknowledged. The response says
  `lost=<count>` when events were dropped for a full buffer (below) after
  event `s − 1`: the counts of the `LOST` events from `s` on and of the
  events dropped and not yet reported. The `LOST` events still come; a host
  does not count their events twice.
- `IN <pin> <level> <time>`: a configured input changed to `level`. A
  change begins at its first edge; an edge that comes less than `debounce`
  µs after the one before belongs to the same change, even if the level
  went back in between. The change is reported once the input has stayed
  at the new level for `debounce` µs (that long counts) and carries the time
  of its first edge. An input back at its reported level before that is
  not reported. A device that missed edges (e.g. a full queue behind an
  interrupt) MUST NOT keep a level that no longer holds until the next
  edge comes: it reads every configured input again, and one whose level
  is not the one it last saw changes at the time it is read, as if an edge
  came then. A change under way begins its `debounce` anew, since nothing
  tells whether the level held.
- `LINK <output> held|released <time>`: see section 4.5. An input's `IN`
  event comes before the `LINK` events it causes, these in the order of
  the links in the configuration, as are the `LINK` events of a
  configuration that comes into force.
- `LOST <count> <time>`: `count` events were dropped because the buffer
  was full (below); `time` is when the device buffered this event.
- `SAFE <time> <reason>`: the device entered the safe state (section 4.6),
  e.g. cut the track power, because of `reason`: `watchdog`, `bye`
  (section 4.7) or `power` (it started so). Buffered like every event, so a
  host that resumes the session after a break learns when and why it
  happened.
- `SETTING <key> <time>`: the setting `key` changed at the device other
  than by `SET END` (section 4.8).

**Buffer.** The device numbers each event as it buffers it and keeps it
until it is acknowledged; acknowledged events leave the buffer. The buffer
MUST hold at least 256 events. When it is full, a new event is dropped: it
gets no number, and the device counts it. As soon as there is room again,
the device buffers `LOST` with that count, before any newer event but
`SAFE`. One place is kept for `SAFE`: any other event that would take the
last free place is dropped too, and `LOST` waits until a place besides that
one is free. A `SAFE` that finds that place taken is dropped and counted
like any other. The times of events need not rise with their numbers (an
`IN` carries the time of its first edge, a `FALSESTART` (preliminary,
section 5) the time of the false start). Events due at the same instant are
buffered in this order: changes of inputs by ascending pin, each followed by
the `LINK` events it causes, then the watchdog's `SAFE`; events sent again
at that instant go out before new ones.

**Sending again.**

- The host acknowledges at least every 250 ms while events arrive. An
  `A<s>` beyond the last event given acknowledges up to that one.
- If an event stays unacknowledged for 1 s, the device sends again from
  the first unacknowledged one. The second counts from the latest of:
  `START`; the last acknowledgement that acknowledged something new; the
  last sending again, by this rule or for an `N`; and the first sending of
  an event while all before it were acknowledged. A whole second counts.
- `N<s>` makes the device send again from `s` on, at once. An `N` for an
  event already acknowledged, or beyond the last event given, or before
  `START`, is ignored; an `A` counts also before `START`.
- The host takes in every event exactly once and in order of its number:
  it drops numbers it already has, takes no event while an earlier one is
  missing, and asks with `N<s>` for the first missing one when it sees a
  gap or drops a line (section 2), once for each gap; if event `s` has not
  come 1 s later, it asks again. It acknowledges events it does not know
  and otherwise ignores them.

After a break, a host continues its session only with
`HELLO 1 resume=<session>` before the session expires (section 4.1), and
only if the device answers `OK` with the `boot` and `cfg` of the session
and a `last` not below the last event the host took in. Otherwise it MUST
NOT continue the session: if the resume was answered `OK`, it ends the
session with `BYE`; then it begins a new one or ends the connection. A host
that continues MUST take in every event up to that `last` before it sends
`OUT` or `DRIVE` (preliminary, section 5), so that it knows of every `SAFE`
and every input that changed meanwhile.

### 4.5 Outputs

```
C11 OUT 5=H
R11 OK
C12 IO
R12 LEVEL 4 H
R12 LEVEL 5 H
R12 LEVEL 46 H
R12 OK
```

`OUT <pin>=H|L …` sets one or more configured outputs at once. `IO` gives
the level of every configured pin, by ascending pin number (with no
configuration, just `OK`). Blinking (e.g. a yellow start light) is the
host's doing. `OUT` and `RELEASE <output> …` change nothing unless every
pin they name is fine, and answer the first that applies of `bad_args`
(no pin, a pin twice, a malformed one), `no_such_pin` and
`not_configured` (not an output of the configuration in force).

**Links.** A link switches an output in the device itself, within
microseconds and even while the host is busy or gone, e.g. a chaos button
that cuts the track power at once. When the debounced input reaches `when`,
the device sets the output to `set` and *holds* it; so it does when a
configuration comes into force while the input's reported level already
is `when` (below; for an input new in the configuration the level it reads
then, without waiting for `debounce`):

- `mode=latch` (a button): the link holds the output until the host sends
  `RELEASE <output> …`.
- `mode=follow` (a switch): the link holds the output while the input
  stays at `when`; `RELEASE` does not end that.

An output is held while any of its links holds it, always at its `safe`
level. Each output has a *wanted* level: its `init` when a configuration
makes it an output (its `safe` level in the safe state; an output that
stays configured with the same `safe` keeps its wanted level and level,
one whose `safe` changes counts as new), its `safe` level from
when the device enters the safe state (section 4.6), and the level `OUT`
asks for when it names the output. While an output is held, `OUT` for it is
answered `OK` but only changes its wanted level; on release the output
takes its wanted level. So a host that has not yet seen the button can
never switch the power on again by mistake. The device reports both as
events: `LINK <output> held <time>` when the output becomes held and
`LINK <output> released <time>` when no link holds it any more, besides the
input's own `IN` event. `IO` gives the level the output has, held or not,
and for an input its reported (debounced) level. The time of a `LINK` event
is when the output was switched: when the input's change was reported, when
the configuration came into force, or when the `RELEASE` came. `RELEASE` of
several outputs gives their events in the order named; an output still
held, or not held at all, is left as it is, without an event, and
`RELEASE` does not end the safe state.

When a configuration comes into force, an input whose `CFG IN` line stays
the same keeps its reported level and a change under way; any other input
starts at the level it reads. A link that is also in the new one, unchanged
(the same input, output, `when`, `set` and `mode`, its input's line
unchanged and its output kept, i.e. with the same `safe`), keeps its state,
holding or not; every other link of the new configuration holds if its
input's reported level is `when`. Then an output that no link holds any
more is released and takes its wanted level, as on `RELEASE`
(`LINK released`, by ascending output, also when it is no longer
configured, and for every held output on `CFG CLEAR`), and an output held
now but not before is held (`LINK held`, in the order of the links); an
output held before and after gives no event. Links count in `cfg` like
every other configuration line.

### 4.6 Tick, clock and safe state

- The device sends `T <time>` at least every 250 ms, also while it carries
  out a command that takes long (e.g. storing; a device SHOULD erase flash
  in steps so that ticks, links and the watchdog go on). The host takes it
  as the device clock now and as a sign of life; after 1.5 s without any
  line the connection counts as broken. On a slow link a device SHOULD
  send a tick before events that wait, and SHOULD NOT send events again
  while lines it sent before still wait to go out; the second of sending
  again (section 4.4) then counts from when they went out.
- The host sends a line that counts (section 2; not `INFO`) at least every
  second (`C<n> PING` if nothing else, whose response is `OK <time>`; while
  it waits for a response, the command again with its number, section 2).
  After the watchdog time without a line that counts (lines on other
  connections do not count, section 3), the device enters the safe state and
  keeps buffering events. The host chooses the watchdog time
  (`CFG WATCHDOG`) and SHOULD treat a break shorter than it as harmless if it
  resumes its session (section 4.1): the outputs never changed. The watchdog
  runs while outputs are configured or the device has the capability `halt`
  (preliminary, section 5); the time without a line counts from the last
  line that counts (section 2; a valid `HELLO` too, also one that resumes on
  a new connection), and reaching the watchdog time exactly counts (the
  device starts in the safe state, so before any session there is nothing
  for it to do). The safe state has two parts, the outputs and the cars
  (only with `halt`), each ended apart (below); the watchdog strikes only
  while one of them is not in the safe state, and then puts both in it.
- **Safe state.** Every configured output is at its `safe` level (where a
  link holds it anyway, section 4.5). A device with the capability `halt`
  (preliminary, section 5) also stops every car, as `DRIVE halt` does, and
  turns its own start lights off, as `LIGHTS stop` does. Entering the safe
  state, the device forgets the levels `OUT` asked for before: every
  output's wanted level becomes `safe`. The device enters it when the
  watchdog strikes, at the end of every session (on `BYE`, and when the
  session expires, section 4.1), on `RESTART` (section 4.8), `UPDATE APPLY`
  and `BOOTLOADER` (section 8), and at power-up. So a device without a
  session is always in it, and every session begins in it. Only the host
  ends it, in its session: its first `OUT` answered `OK` for the outputs
  (also one that names only held outputs) and its first `DRIVE` answered
  `OK` for the cars. Outputs that `OUT` does not name stay at `safe` until
  an `OUT` names them. Until then nothing else takes an output from its
  `safe` level: a configuration that comes into force puts its outputs at
  `safe`, not `init`, and `CFG CLEAR` does not end the safe state. The safe
  state holds also while no output is configured, so a configuration that
  comes into force then stays at `safe` (a device with inputs only just
  reports `safe=1`). After a new session, or a session resumed after a
  break, the host MUST set the outputs again.
- **Reporting it.** Each time the device enters the safe state while one of
  its parts is not in it, with an output configured or the capability `halt`
  (preliminary, section 5), it buffers the event `SAFE` with the time it
  entered it and the reason (`BYE` buffers it before its response); one
  place in the buffer is kept for it (section 4.4). On `RESTART`,
  `UPDATE APPLY` and `BOOTLOADER` it buffers none, since the restart empties
  the buffer; starting at power-up with an output configured or the
  capability `halt`, it buffers `SAFE <time> power` first. A session that
  expires buffers no `SAFE` of its own: with an output configured or the
  capability `halt` the watchdog runs, its time is at most 60 s (section
  4.3) and counts from the same last line, so the device is in the safe
  state by then (when both fall on the same instant, the watchdog strikes
  first); without either, there is nothing to report. `safe=` in `HELLO` and
  `INFO` tells whether the device is in the safe state now.
- `TIME` answers `OK <time>`.
- In the response to `PING` and `TIME`, `<time>` is the device clock when
  the device read the command. A device SHOULD answer them at once, so a
  host may compare the device clock with its own: the device read the
  command between the host sending it and the response arriving.

### 4.7 Bye

`BYE`: the device enters the safe state (section 4.6), keeps its buffer
and configuration and waits for the next session. Its session ends: it can
no longer be resumed and the device is free (section 4.1), and its
connection is no longer active (section 3). So a `BYE` sent again there,
after its response got lost, is dropped unanswered: the host checks with
`INFO` that the device reports `held=0`.

### 4.8 Settings (capability `settings`)

Settings are what a firmware lets people choose besides the configuration:
which radios are on, the Wi-Fi network, how bright a lamp is. The device
describes each of its settings, and the host shows and changes them
without knowing them beforehand. So a firmware can add settings without a
new version of OSRP and without new code in hosts. This specification
fixes no settings; the keys below (`radios`, `wifi_ssid`, …) are examples.

```
C13 SETTINGS
R13 SETTING radios set values=wifi,ble value=wifi,ble auth=1 restart=1 group="Radio" label="Radios"
R13 SETTING wifi_ssid text max=32 value="Basement" auth=1 restart=1 group="Radio" label="Wi-Fi network"
R13 SETTING wifi_password secret max=63 empty=1 auth=1 restart=1 group="Radio" label="Wi-Fi password"
R13 SETTING brightness int min=0 max=100 step=10 unit=% value=60 label="LED brightness"
R13 SETTING led_mode enum values=off,steady,blink value=steady label="Status LED"
R13 OK
C14 AUTH hmac
R14 OK nonce=9F3C51A2E07B44D1C8A6F2B0915E3D7A
C15 SET BEGIN
R15 OK
C16 SET brightness=80
R16 OK
C17 SET wifi_ssid="Track 2"
R17 OK
C18 SET END proof=…
R18 OK restart=1
C19 RESTART
R19 OK
```

**Listing.** `SETTINGS [<key>]` gives every setting, or only the one named
(`no_such_setting` if there is none), one data line each, in the order a
host shows them. `SETTING <key> <type> [key=value …]` describes one. The
`key` is 1–32 bytes of `a`–`z`, `0`–`9`, `_` and `.`; it keeps its meaning
in every firmware version, and a setting whose meaning changes gets a new
key. The `type` decides the fields that belong to it and the values it
takes; a device sends the fields of a type in the order of this table:

| Type | Fields | Value |
| --- | --- | --- |
| `bool` | | `0` or `1`. |
| `int` | `min`, `max`, `step` (default 1, at least 1), `unit` (optional token, e.g. `ms`, `%`) | A whole number from −2³¹ to 2³¹−1, from `min` to `max` (`min` ≤ `max`), `min` plus a whole multiple of `step`. |
| `enum` | `values=<a>,<b>,…` | One of `values`. |
| `set` | `values=<a>,<b>,…` | Any of `values`, each once, joined by commas in any order; empty for none. The device gives them in the order of `values`. |
| `text` | `max` (1–64 bytes) | A string of at most `max` bytes of UTF-8, counted without quotes and escapes; may be empty. |
| `secret` | `max` (1–64 bytes) | As `text`, but never sent by the device (section 7.3). |

Choices in `values` are 1–16 bytes of `a`–`z`, `0`–`9` and `_`, at most 8
per setting. After the fields of its type, a device sends these, in this
order:

- `value=<value>`: the value stored; a `text` value is a quoted string,
  an empty `set` or `text` is `value=`. A `secret` has `empty=1` or
  `empty=0` instead, saying only whether one is stored.
- `auth=1`: changing the setting needs a proof (section 7.1). Reading
  never does.
- `restart=1`: a change takes effect only after the device restarts.
- `pending=1`: the value stored differs from the one in force; it waits for a
  restart.
- `group="…"`: optional, a heading in English, at most 32 bytes. Settings
  with the same group are shown together under it, the groups in the order
  they first come; settings without a group are shown without a heading.
- `label="…"`: what the setting is called, in English, at most 48 bytes.
- `help="…"`: optional, a sentence in English for people, at most 96
  bytes.

A device has at most 64 settings. Each `SETTING` line MUST fit in 255
bytes (section 2) with the longest value the setting can have, as sent
with its escapes, and with `pending=1`, as `R65535 SETTING …` with its
checksum; a device leaves out `help` or
shortens its texts until it does, and MUST NOT offer a setting that still
does not fit. A host shows a setting of a type it does not know with its
value as text and does not offer to change it.

**Language.** Keys and choices are for programs, the texts for people. A
host MAY show texts of its own, e.g. translations, for keys and choices it
knows; otherwise it shows the device's texts and the choices as they are.
A device SHOULD therefore choose choices that people can read (`wifi`,
`ble`).

**Changing.** Settings are changed together, as the configuration is
(section 4.3): between `SET BEGIN` and `SET END` the device collects the
changes; `END` checks them, stores them and puts them in force. If anything
is wrong, nothing changes:

- `SET <key>=<value>` collects one change, e.g. `SET brightness=80` or
  `SET wifi_ssid="Track 2"`; this `key=value` is the command's argument,
  not a field to be ignored (section 2). It is answered at once, `OK` or
  `ERR` with the first that applies of: `no_such_setting`, `insecure_link`
  (a secret over TCP, section 7.3), `auth_required` (a setting with
  `auth=1` while the device has no key, section 7.2), `too_long` (a
  `text` or `secret` over `max`), `bad_args` (any other value the setting
  does not take). A refused line spoils the collection: `SET END` then
  answers `ERR` with the code of the first refused line.
- `SET END [proof=<proof>]` needs a proof once a change of a setting with
  `auth=1` is collected (section 7.1). After a refused line, whose code
  comes first, it checks the proof before anything else. Then it checks the
  changes together; values the device does not take together are
  `bad_args`, with a text saying why. If storing fails, it answers
  `storage`.
- A later change of the same key replaces an earlier one.
- `SET END` without `SET BEGIN`, and a `SET <key>=<value>` outside one, is
  `not_configured`, before any other code. A `SET BEGIN` while collecting
  starts afresh. After `SET END`, whatever it answers, nothing is being
  collected. A valid `HELLO`, `BYE`, the end of the connection and the
  end of the session drop what is collected: nothing changes.
- `SET END` answers `OK`, with `restart=1` while any setting is
  `pending=1`. Changes of settings without `restart=1` are in force when
  the response is sent; one that ends the host's own connection (e.g. the
  radio it uses switched off) takes effect after the response; the session
  then goes on without a connection, and the host resumes it over a
  transport still on, or leaves it to expire (section 4.1).

**Restart.** `RESTART` answers `OK`, then the device enters the safe state
and restarts as after power-up: a new `boot`, a new clock and an
empty buffer. It needs no proof, since a host can cut the power
with `BYE` anyway. A host SHOULD NOT send it while a race runs and SHOULD
tell people when settings wait for a restart. After `RESTART` the host
connects again and starts a new session. A host that missed the response
and finds a new `boot` does not send `RESTART` again.

**Storage.** A device keeps its settings across restarts, with or without
the capability `persist` (which is about the configuration and the name).
A device that cannot reports `CAP settings volatile=1`: its settings go
back to the firmware's defaults at every start, and none has `restart=1`.

**Changes from elsewhere.** Settings may change at the device itself, by
a button, a reset at the device or the firmware's own logic, or by another
host. A host SHOULD read `SETTINGS` again after every `HELLO`, before it
shows or changes them, and not keep them from an earlier session.

When a stored value changes other than by `SET END`, the device buffers the
event `SETTING <key> <time>` (section 4.4), one for each setting that
changed, in the order `SETTINGS` lists them; `time` is when the change was
made, on the device clock. The event has no value, so a secret never shows
in it: the host reads the setting again with `SETTINGS <key>`. It is
buffered like every event, also while no host is connected; a new session
starts after it (section 4.4), and the host reads every setting after
`HELLO` anyway. A pending value that comes into force at a restart is no
change: the new `boot` tells the host to read again. A later version may
add an id of the settings in `HELLO`, as `cfg` is for the
configuration.

Settings are apart from the configuration: `cfg` in `HELLO` does not cover
them, and `CFG CLEAR` and `KEY clear` leave them as they are.

### 4.9 Conformance

The [session vectors](test-vectors/sessions/) are conversations between a
host and a device, line by line, that both ends test against. Where this
specification and a vector disagree, the vector is wrong.

## 5. Digital tracks (capabilities `cars`, `halt`, `lights`; preliminary)

**Preliminary.** No reference implementation implements this section yet,
and no test vectors cover it (section 4.9). It may still change in ways
that break devices and hosts built on it now.

A digital device recognises cars by their id (e.g. the infrared code that
digital cars send) or bridges to a digital central unit. It reports cars at
sensors instead of levels:

```
C20 CFG BEGIN
R20 OK
C21 CFG SENSOR 1 pin=4
R21 OK
C22 CFG END
R22 OK cfg=7911ED85F6CFCAF2
E40 CAR 1 3 18350211
C23 DRIVE halt
R23 OK
C24 DRIVE free
R24 OK
C25 LIGHTS start
R25 OK
E41 LIGHTS 1 20000000
E46 GO 25731400
E47 FALSESTART 2 25100000
```

- `CFG SENSOR <sensor> [pin=<pin>]`: a configuration line (section 4.3)
  for a sensor with number `sensor` (1–128), on a pin if the device
  recognises cars itself.
- `CAR <sensor> <car> <time>`: car `car` (1 to the `max` of `CAP cars`)
  passed sensor `sensor`.
- `DRIVE free|halt|countdown` (`halt`): let every car drive, stop them all,
  or hold them at the start for start lights the host runs (with
  `LIGHTS start` the device's own lights hold them until `GO`). In the
  safe state (section 4.6) the cars stay stopped until the host's next
  `DRIVE` answered `OK`.
- `LIGHTS start|stop` (`lights`): the device runs start lights of its own;
  it reports `LIGHTS <red lights on> <time>`, `GO <time>` (lights out, the
  start) and `FALSESTART <car> <time>`. The lights do not end the safe
  state: while the cars are in it, `LIGHTS start` is `ERR busy`.

The host decides which car id is a lane and what each sensor means (start
and finish, timing point, refuel zone, speed trap).

## 6. Capabilities

Every device MUST support `HELLO`, `INFO`, `CAPS`, `START` (with its `LEVEL`
lines), `PING`, `TIME`, `BYE`, acknowledgement and sending again (`A`, `N`,
the event `LOST`), ticks and log lines (`T`, `L`).

| Capability | Meaning | Lines |
| --- | --- | --- |
| `io` | configurable inputs and outputs (analog tracks: sensors, relays, buttons, lamps), with links between them | `PINS`, `CFG BEGIN/END/CLEAR/WATCHDOG`, `CFG IN/OUT/LINK`, `IN`, `LINK`, `SAFE`, `OUT`, `RELEASE`, `IO` |
| `persist` | stores its configuration and name | `CFG END save=1`, `NAME "…"` |
| `update` | firmware update over the connection (section 8), with a proof; `max=<bytes>`; `trial` in `HELLO` and `INFO` | `UPDATE …`, `AUTH`, `KEY` |
| `bootloader` | restarts into its maker's bootloader (section 8), with a proof | `BOOTLOADER`, `AUTH`, `KEY` |
| `cars` | recognises car ids at sensors; `max=<highest id>` (preliminary, section 5) | `PINS`, `CFG BEGIN/END/CLEAR/WATCHDOG`, `CFG SENSOR`, `CAR` |
| `halt` | stops and releases every car at once, and stops them in the safe state (preliminary, section 5) | `CFG BEGIN/END/CLEAR/WATCHDOG`, `DRIVE`, `SAFE` |
| `lights` | runs start lights of its own (preliminary, section 5) | `LIGHTS`, `GO`, `FALSESTART` |
| `settings` | settings the device describes and the host changes (section 4.8); `volatile=1` if they are not kept across restarts | `SETTINGS`, `SET`, `RESTART`, `SETTING` (event); `AUTH`, `KEY` with a setting marked `auth=1` |

A device without `io`, `cars` and `halt` has no configuration: it reports
`cfg=none`.

Reserved for later versions: `car_settings` (speed, brake and fuel per car),
`telemetry` (throttle values, not buffered), `sync_out`/`sync_in` (section
9), `adc`, `pwm`.

## 7. Security

Racing itself needs no authentication in version 1.0: serial links are
local, TCP is meant for the local network only, and Bluetooth LE relies on
its own pairing. **Changing the device's firmware does**, since otherwise
anyone who reaches the device could replace it, and so do restarting it
into its bootloader, changing its key and changing each setting the device
marks with `auth=1` (section 4.8). Each such action carries a proof of its
own (section 7.1), so that an attacker in the middle of a link, who passes
the host's lines on, can carry out nothing but what the host asked for.

**Who can disturb a race.** A device has one session at a time and gives
it to no other host (section 3), so a stranger who reaches the device
cannot stop a race by greeting it, and `INFO` disturbs nothing. What a
stranger can still do:

- Occupy a free device by greeting it first, and keep it as long as it sends
  a line that counts (section 2) at least every 60 s. The owner then waits
  until the stranger says `BYE` or falls silent (the session expires 60 s
  after its last line, section 4.1), or restarts the device at the device
  (e.g. by its power).
- Where it reads the traffic (TCP, or a serial link that a radio module
  bridges), read the `session` id and resume the session in the host's
  place, which can stop a race (section 7.3).
- Where it can write to the active connection itself, send any line in the
  host's place without an id: `BYE`, `OUT` or anything else. That is so on
  a serial link that a radio module or a program bridges (e.g. a Wi-Fi or
  Bluetooth serial adapter, a serial server on a network), and on a serial
  port that another program on the host's computer opens. On such a link
  a stranger is the host as far as the device can tell. Only `INFO` and a
  refused `HELLO`, which a program may send to see what it reached, count
  for nothing (section 2), so a program that merely asks cannot keep a
  session alive or the track powered once the host has gone.
- Open connections, of which the device closes the oldest that is not
  active when it runs out of room (section 3), and so delay a host that
  resumes.

Where that matters, a device SHOULD switch off the transports a race does
not use (section 3), take Bluetooth LE hosts only with a bond (section
3.2) and be reachable over TCP only on a network that people trust.

Bluetooth LE pairing without a display or keys on the device ("Just
Works") does not protect against an attacker in the middle while pairing,
and with LE legacy pairing (devices without LE Secure Connections) not even
against a listener: whoever records the pairing derives the keys, can read
the traffic and can pose as the host.
The pairing window (section 3.2) narrows this to the moments when someone
opens it at the device; it does not remove it. Firmware stays protected by
section 7.1, whose key is set only over a serial link or at the device
itself (section 7.2).

### 7.1 Proofs (`hmac`)

A device with the capability `update` or `bootloader`, or with a setting
marked `auth=1` (section 4.8), MUST support the method `hmac` and list it
in `HELLO` as `auth=hmac`. A *protected action* needs a proof:
`UPDATE BEGIN` (section 8), `BOOTLOADER`, `KEY set` while the device has a
key, `KEY clear` (section 7.2), and `SET END` with a change of a setting
marked `auth=1` collected (section 4.8). Everything else works without.

```
C40 AUTH hmac
R40 OK nonce=9F3C51A2E07B44D1C8A6F2B0915E3D7A
C41 BOOTLOADER proof=…
R41 OK
```

- The key is a random 32-byte secret shared by the device and the host,
  which keeps it per device `uid`.
- `AUTH hmac` answers a fresh nonce of 16 bytes from a cryptographic random
  source, as 32 hex digits. The device keeps one nonce at a time, the last
  it gave. It is good for one proof on its connection until 60 s have
  passed: the next command that carries a `proof`, whatever command it is,
  uses it up, whether the proof is right or not, and a new `AUTH`, any
  valid `HELLO`, the end of its connection and the end of the session drop
  it.
- The protected action carries the field `proof=<64 hex digits>`:
  HMAC-SHA256 with the key over the nonce's 16 bytes, then the `uid` as
  `HELLO` gives it, a `\n`, and the text of the action, each of its lines
  ending in `\n`:

  | Action | Text |
  | --- | --- |
  | `UPDATE BEGIN` | `UPDATE <the image's SHA-256>` |
  | `BOOTLOADER` | `BOOTLOADER` |
  | `KEY set` | `KEY set <the new key>` |
  | `KEY clear` | `KEY clear` |
  | `SET END` | `SET`, then a line `<key>=<value>` for each change collected, by key in ascending byte order |

  Hex digits in the text are upper case. A value is the one collected,
  unquoted and unescaped: a `text` or `secret` as its bytes, a `set` with
  its choices in the order of `values`, a number without leading zeros.
  So `SET radios=ble` and `SET wifi_ssid="Track 2"` are proved as
  `SET\nradios=ble\nwifi_ssid=Track 2\n`.
- The device checks the proof before it carries out anything of the
  action. It answers an action without a proof with `ERR auth_required`,
  and one whose proof is wrong, or comes without a nonce, with
  `ERR auth_failed`; until one second has passed after `auth_failed`, it
  answers `AUTH` with `ERR busy`, whatever the connection (a device without
  a key answers `auth_required` first). Where no proof is needed, or the
  action is refused for another reason first (e.g. `SET END` after a
  refused line), a `proof` is not checked and brings no `busy`, but it
  uses up the nonce all the same.
- So a proof is good for the one action it names, once: a listener learns
  nothing it can use again, and an attacker in the middle can only hold
  the action back, for 60 s at most, or let it happen as asked. The key
  never crosses the link after it is set.

### 7.2 Setting the key

- `KEY set <64 hex digits>` sets the key, and `KEY clear` removes it. A
  device takes both **only over a serial link** (USB or UART), which needs
  a cable at the device, and answers them over TCP and Bluetooth LE with
  `ERR insecure_link`. A UART that a radio module bridges (e.g. a
  Bluetooth or Wi-Fi serial adapter) is no serial link for `KEY`: the
  firmware MUST NOT take `KEY` over it, and documents which links it
  takes. A device without a key takes `KEY set` as it is;
  with a key, `KEY set` needs a proof (section 7.1), and `KEY clear`
  always does.
- A forgotten key is cleared on the device itself, e.g. by holding a button
  at power-up; the firmware documents how. Clearing the key never clears
  the firmware.
- A device without a key answers `AUTH`, every protected action (section
  7.1) and `SET` of a setting marked `auth=1` with `ERR auth_required`: it
  needs a key first. Over TCP and Bluetooth LE, `insecure_link` comes
  before that for `KEY`.
- A device without a serial link gets its key in a way of its own at the
  device itself, outside OSRP, which its firmware documents.

### 7.3 Settings and secrets

- Any host may read every setting. A device MUST mark with `auth=1` each
  setting whose change could take the device from its owner or cut hosts off
  it: which radios are on, the Wi-Fi network and its password, and the like.
- A `secret` never leaves the device: not in `SETTINGS`, not in `L` lines,
  error texts or mDNS. `empty=0` says only that one is stored. Nor does a
  `session` (section 4.1) show anywhere but in the response to its `HELLO`.
- On TCP the lines are not encrypted: anyone who sees the traffic on the
  network reads them, and `hmac` proves who the host is but hides nothing.
  So a host MUST NOT send a `SET` of a secret over TCP, and a device MUST
  refuse one that comes over TCP with `ERR insecure_link`, so that a host
  doing it fails at once instead of leaking secrets unnoticed.
- Whoever reads the `session` of `HELLO` on TCP, or on a serial link that a
  radio module bridges, can resume the session in the host's place, keeping
  the track powered or stopping it, and, once it has sent a line after its
  resume, keeps the host out until the session ends (section 4.1). As for
  everything on TCP this is accepted for 1.0; an attacker in the middle can
  do anything the host can anyway.
- That is why a resume gives the session a new id rather than keeping it for
  the whole session (section 4.1). A listener reads every id the device
  gives on TCP, so neither way keeps it out; but an id seen once, in a
  trace, a log or a moment of listening, resumes only until the host resumes
  next (and sends its first line after that), instead of for the rest of the
  session whatever the host does. And a host whose session someone else
  resumed learns it at its next resume, from `no_session`, once the other
  has sent a line that counts after its resume; until then the kept id
  lets both resume in turn. The kept id (section 4.1) is good only from a
  resume until a line that counts follows it, the moment in which a lost
  response leaves the host without the new id.
- A secret is set over a serial link, or over Bluetooth LE, whose link is
  encrypted, with the limits of its pairing described above. Once TCP has
  TLS (section 7.4), a device MAY take secrets over it.

### 7.4 Later

So that more can be added without a new major version:

- `HELLO` and `INFO` are always answered. A device MAY list further
  methods in `auth=` (one it does not offer is `ERR unsupported` to
  `AUTH`), and a later version may protect more (e.g. a login
  for a whole session, with no events until then).
- TLS for TCP would wrap the stream before the first line; the lines stay
  the same.
- Signed firmware images (checked by the device against a public key it
  keeps) may follow, so that even a host with the key can only install
  firmware from its maker.

A host that does not know a method in `auth=` reports that the device wants
authentication rather than failing silently.

## 8. Firmware update (capability `update`)

Only with a proof (section 7.1), and only while no race runs: a host MUST
NOT update a device while it runs a race, which the device cannot know.
The device writes the new image to a second slot and switches only after
checking it; the new firmware then runs *on trial* until the device keeps
it, and until then any restart falls back to the firmware before (below).

```
C29 AUTH hmac
R29 OK nonce=4E8D20B7A1C35F6902EB7D4C18A6F3E5
C30 UPDATE BEGIN size=1440 sha256=3f9a… version=0.2.0 proof=…
R30 OK chunk=144
C31 UPDATE DATA 0 <Base64 of 144 bytes>
R31 OK
…
C40 UPDATE DATA 1296 <Base64 of 144 bytes>
R40 OK
C41 UPDATE END
R41 OK
C42 UPDATE APPLY
R42 OK
```

After the restart, the host greets the new firmware and holds its session
until the device has kept it:

```
C1 HELLO 1
R1 OK proto=1.0 fw=0.2.0 board=esp32-s3 uid=7C1F0A93D2E4 name="Basement" boot=A41C07D2 cfg=024A23FEB0AF9C01 last=1 conn=1 session=6E0B93F1C2D84A57 safe=1 trial=1 auth=hmac
C2 PING
R2 OK 1250000
…
C31 INFO
R31 OK proto=1.0 fw=0.2.0 board=esp32-s3 uid=7C1F0A93D2E4 name="Basement" boot=A41C07D2 conn=1 safe=1 held=1 trial=0
```

- `BEGIN size=<bytes> sha256=<hex> [version=<v>] proof=<proof>` binds the
  update to the image's SHA-256 by its proof, before any data is written:
  only an image with that SHA-256 can be applied. `version` is the image's
  firmware version, for people; the proof does not cover it, so a device
  does not show it as checked (the new firmware reports its own `fw`). A
  `size` over the `max` of `CAP update` is `too_long`; a refused `BEGIN`
  leaves an update under way as it was. It answers the size of a block,
  `chunk`, small enough that every `DATA` line fits in 255 bytes. A `BEGIN`
  while an update is under way starts afresh; a valid `HELLO`, the end of
  the connection and the end of the session (`BYE`, expiry) drop an update
  under way.
- `DATA <offset> <base64>` gives the bytes from `offset` on: `offset` is a
  multiple of `chunk`, and the block is `chunk` bytes long, the last one
  up to `size` (else `bad_args`). Blocks may come in any order and again;
  the host MAY send up to 8 before waiting for their responses.
- `END` checks that every byte came and the SHA-256, and answers
  `ERR update_failed` if not; the update then ends and the old image
  stays. After `END` answered `OK` the image is sealed: `DATA` is
  `not_configured`.
- `APPLY`, once `END` answered `OK`, checks the SHA-256 of the image as
  written once more (`ERR update_failed` if it differs, the update ends),
  answers `OK`, then the device enters the safe state and restarts with
  the new firmware, which has a new `boot`, reports its new `fw` in
  `HELLO` and runs on trial (below). It needs no proof of its own, since
  only the image that `BEGIN` proved can be applied.
- `DATA`, `END` and `APPLY` without an update under way, and `APPLY`
  before `END` answered `OK`, are `not_configured`.
- `END` and `APPLY` answer only once their check of the image is done,
  which may take a while. Meanwhile the device MUST answer every other
  command as usual, so outputs, the watchdog, events and the session go
  on, and a host MAY send such commands (e.g. `PING`, `OUT`) without
  waiting: their responses may come before the one to `END` or `APPLY`,
  which is then the last command (section 2) once sent. A further
  `UPDATE BEGIN`, `DATA`, `END` or `APPLY` with a new number is `busy`,
  whatever its fields; the same number again is dropped (section 2).
  Whatever drops an update under way (above) drops it during the check
  too, and `END` or `APPLY` then gets no response.

**Trial.** A firmware that `UPDATE APPLY` started runs on trial until the
device *keeps* it; `trial` in `HELLO` and `INFO` (section 4.1) says which:

- `trial=1` from the first start of a firmware applied by `UPDATE APPLY`
  until the device keeps it. Until then every restart, whatever its cause
  (power, `RESTART`, `UPDATE APPLY`, `BOOTLOADER`, a crash), starts the
  firmware before it again: a new `boot` and the `fw` before.
- `trial=0` once the device has kept it, from that moment on and in every
  answer after it, until the next `UPDATE APPLY`; and always for a
  firmware that was not applied so. A device whose new firmware is kept at
  once, without a trial, always reports `trial=0`. It never goes from `0`
  to `1` but by a restart after `UPDATE APPLY`.
- When the device keeps a firmware is its own rule, which its firmware
  documents. A host may rely on this much: the device keeps it only after
  a host has held a session with it, and it does keep it once a session
  in which lines that count (section 2) came at least every second and
  the watchdog did not strike has gone on so for 60 s on one connection (a
  break, also one bridged by a resume, may begin the time again). A rule
  MAY take less (e.g. a `BYE` after a while), never more.
- While `trial=1`, a device MAY refuse `UPDATE BEGIN` with `ERR busy`,
  since its other slot still holds the firmware before.

So a host confirms an update so: after `APPLY` answered `OK` it connects
again and greets the device; a new `boot` with the image's version in `fw`
and `trial=1` means the new firmware runs on trial. The host keeps the
session as for a race, with lines that count (`PING`; `INFO` does not
count), and asks `INFO` (on the active connection or another) until it
reports `trial=0`: from that answer on the new firmware is kept. A
`boot` that changes again meanwhile, or the `fw` before, means the device
fell back. A `trial` that is still `1` after 60 s of such a session means
the device does not keep the firmware as this section asks; the host
reports it rather than waiting longer. A host that ends the session before
`trial=0` leaves the outcome to the device's rule.

**Bootloader** (capability `bootloader`): `BOOTLOADER proof=<proof>`
answers `OK`, then the device enters the safe state and restarts into its
maker's bootloader (e.g. to be flashed over USB), where it speaks no OSRP
until its firmware starts again.

## 9. Several devices (reserved)

Each device has its own clock. Lap times are exact without synchronisation
as long as a lane's start and finish (and its timing points) are on one
device. To compare times of several devices, a later version adds a sync
wire: one device (`sync_out`) sends a short pulse every second on a pin and
reports it as an event `SYNC <time>`; the others (`sync_in`) take it on an
input and report it the same way. The host matches the pulses and so knows
the offset and drift of every clock.

## 10. Example: an analog track with two lanes

```
C1 INFO
R1 OK proto=1.0 fw=0.1.0 board=esp32-s3 uid=7C1F0A93D2E4 name="" boot=5D21A7F0 conn=0 safe=1 held=0
C2 HELLO 1
R2 OK proto=1.0 fw=0.1.0 board=esp32-s3 uid=7C1F0A93D2E4 name="" boot=5D21A7F0 cfg=none last=0 conn=1 session=8C04E2F7A1B35D96 safe=1
C3 CAPS
R3 CAP io
R3 OK
C4 PINS
R4 PIN 4 GPIO4 in,out,pullup,pulldown
R4 PIN 5 GPIO5 in,out,pullup,pulldown
R4 PIN 6 GPIO6 in,out,pullup,pulldown
R4 PIN 7 GPIO7 in,out,pullup,pulldown
R4 OK
C5 CFG BEGIN
R5 OK
C6 CFG IN 4 pull=up debounce=500
R6 OK
C7 CFG IN 5 pull=up debounce=500
R7 OK
C8 CFG OUT 6 init=H safe=L
R8 OK
C9 CFG OUT 7 init=H safe=L
R9 OK
C10 CFG WATCHDOG 2000
R10 OK
C11 CFG END
R11 OK cfg=9BDFC976DB57CED0
C12 START from=1
R12 LEVEL 4 H
R12 LEVEL 5 H
R12 OK
C13 OUT 6=H 7=H
R13 OK
T 1520003
E1 IN 4 L 1734550
E2 IN 4 H 1741020
A2
T 1770001
```

Checksums are left out above for reading; the [test vectors](test-vectors/)
have them.
