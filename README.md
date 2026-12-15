# OSRP: Open Slot Racing Protocol

Version 1.0, draft. This specification is licensed under
[CC BY 4.0](LICENSE); the [test vectors](test-vectors/) are dedicated to the
public domain under CC0 1.0, so that anyone may build devices and hosts that
speak OSRP.

OSRP is how a race management host (such as SlotPilot) talks to a track
controller ("device") whose firmware is open: an Arduino, an ESP32, an
RP2040, a Raspberry Pi on the network. One protocol covers every transport:
USB or UART serial, TCP and Bluetooth LE carry the same text lines.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in
BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in capitals.
What this specification says a device or a host does, it MUST do.

## 1. Principles

- **Two modes.** Without a configuration from a host the device runs the
  track on its own, as its firmware and its settings say (its *own
  operation*, e.g. chaos buttons that cut the track power). OSRP says only
  when that operation must keep the outputs off (section 4.6). While a
  host's configuration is in force (*host operation*, section 4.3) the
  device runs nothing of its own: it reports its inputs and switches its
  outputs as the host commands. On its own it only switches them off:
  when a chaos input fires or stands at its level (section 4.3), and when
  someone acts at the device while no connection is active, which ends
  host operation (section 4.6).
- **The device reports what happens, stamped with its own clock**: a
  debounced level change of an input pin. Laps, minimum lap times,
  refuelling, penalties and what a chaos call means for the race are the
  host's business.
- **No lanes, no races.** OSRP knows pins. Which pin is which lane is the
  host's configuration.
- **Capabilities, not models.** The device says what it can do (section 6).
  The host uses only what is reported.
- **No event gets lost unnoticed.** Events carry sequence numbers; the host
  acknowledges them; the device keeps unacknowledged events in a buffer,
  sends them again when asked, and counts those a full buffer drops.
- **A break changes nothing.** When the connection to its host ends, the
  device keeps its outputs and its configuration, so that a host can come
  back at any time and go on (section 4.6); `BYE` switches the outputs
  off. So a host that crashes, or a connection gone for long, leaves the
  outputs as they are until a chaos input fires or, once the device has
  noticed the end, someone acts at the device (section 4.6), and a
  host whose configuration is in force SHOULD say `BYE` whenever it stops
  in order (section 4.7).
- **Readable.** Lines are short ASCII text that a person can read. Each
  carries a checksum, so typing them needs a tool.

## 2. Lines

A line is text ending in `\n` (a `\r` before it is ignored), at most 255
bytes long without the line end (`\n` or `\r\n`); a longer line is
dropped, as one with a wrong checksum. It is ASCII, but for text in
double quotes, which MAY be UTF-8; a device need not check that it is
valid UTF-8.

```
C<n> <WORD> [<argument> …] [<key>=<value> …] *<CRC>
R<n> <WORD> [<argument> …] [<key>=<value> …] *<CRC>
E<s> <WORD> [<argument> …] [<key>=<value> …] *<CRC>
A<s> *<CRC>
T <time> <last> *<CRC>
```

Fields are separated by one space. A field is a token (printable ASCII but
space, `"` and `*`) or a quoted string (`"…"`, with `\"` and `\\` as the
only escapes and no control characters, bytes below 0x20 and 0x7F), alone
or right after a token ending in `=`. A quoted string reads as its content
(`name="Basement"` as `name=Basement`, `name=""` as `name=`); alone it is
an argument. `<WORD>` is an unquoted token.

| Kind | Direction | Meaning |
| --- | --- | --- |
| `C<n>` | host → device | Command number `n` (1–65535, then 1 again). |
| `R<n>` | device → host | Response to command `n`: zero or more data lines `R<n> <WORD> …`, then exactly one final line `R<n> OK …` or `R<n> ERR <code> ["text"] …`, unless a `HELLO` cuts it off (*Commands*, below). |
| `E<s>` | device → host | Event with sequence number `s` (1 to 2³²−1, counting from 1 at every start of the device). Buffered until acknowledged (section 4.4). |
| `A<s>` | host → device | Acknowledges every event up to and including `s` (1 to 2³²−1). Takes no argument; no response. |
| `T` | device → host | Tick: `T <time> <last>`, the device clock now and the last event sequence number given (`0` before any). Not numbered, not buffered (section 4.6). |

**Checksum.** Every line, in both directions, ends in a space, `*` and four
upper-case hex digits: CRC-16/CCITT-FALSE (polynomial 0x1021, initial
value 0xFFFF, no reflection, no final XOR; the check value of `123456789`
is `29B1`) over every byte before that space. A line without a checksum,
or with a wrong one, also one in lower case or of another length, MUST be
dropped. So a line cut short never reads as a shorter command.

**Valid lines.** A *valid line* is one the receiver can read: its length,
its fields (each of a form above, with `n` and `s` in their range) and its
checksum are right. From the host only `C` and `A` lines are valid: a
device drops a line of its own kinds (`R`, `E`, `T`) from the host,
e.g. a terminal echoing what the device sent. Likewise a host drops `C`
and `A` lines from the device. A line that is not valid is dropped.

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
- *Numbers* are decimal without leading zeros, without `+`, and with `-`
  only where a value can be negative (never `-0`). A pin number outside
  1–128 is `bad_args`; one the device does not have, `no_such_pin`.
- *Tokens* chosen by the host (the `id` of a configuration, section 4.3)
  are 1–32 bytes of `A`–`Z`, `a`–`z`, `0`–`9`, `_` and `-`.
- *Hex* digits the device sends are upper case; for those a host sends
  (a SHA-256) a device MUST take either case.

**Compatibility.** Unknown `key=value` fields after a line's arguments MUST
be ignored, except in `CFG IN` and `CFG OUT` (section 4.3). Arguments are
never ignored, even where they look like `key=value`: every field after
`OUT`, `SET` or `NAME` is an argument (`OUT 5=H`, `SET brightness=80`;
sections 4.5, 4.8 and 4.1), and so is Base64 ending in `=`. The
`key=value` fields of a command come in any order after its arguments. A
command whose arguments or fields are missing (where required), malformed
or out of their range (e.g. `CFG OUT` without `off=`, or `debounce=2000000`),
that has an argument it does not take (e.g. `PING 5`), or that gives a
field it knows twice, is answered `ERR bad_args`. An unknown command, also
a known one with an unknown word after it (e.g. `CFG FOO`) or none (`CFG`
or `UPDATE` alone), MUST be answered with `ERR unknown_command`; a command
of a capability the device does not have (section 6), with
`ERR unsupported`. A host MUST acknowledge unknown events and otherwise
ignore them, and ignores data lines with a word it does not know, pin
capabilities it does not know and lines it cannot read. Within one major
version, minor versions only add.

**Commands.** A device works on one command at a time. A host MUST wait
for the final response to a command before it sends the next; the
exception is `HELLO` (section 4.1), which it MAY send at any time. The
device takes `A` lines at once, also while it works on a command (they are
not commands and get no response). Of the `C` lines that come while it
works on one, it takes only `HELLO`; any other it drops unanswered. A
valid `HELLO` that comes while the device works on a command calls off
only an update under way before `APPLY` (section 8), finishing only a
step that cannot be broken off (e.g. erasing a block of flash). Any other
command runs to its end and takes effect, but the rest of its response is
not sent. The device then answers the `HELLO`, unless that command
restarts it (`RESTART`, `UPDATE APPLY`): then the host finds a new `boot`
once the firmware runs again. `T` and `E` lines MAY come between the
lines of a response.

**Response time.** The device sends the first line of the response (a data
line or the final response) within 1 s of reading a command; the rest of a
long response may take longer, without 3 s between its lines unless it
began with `WAIT`. If it needs longer for the first line, it first sends
the data line `R<n> WAIT`, as soon as it knows; this holds for a `HELLO`
that waits for a command to end, too. After `WAIT` a host waits for the
final response as long as the connection holds (section 4.6). Without
`WAIT`, a host counts a response as lost when no line of it has come for
3 s, counted from sending the command, then from its last line.

**Lost responses.** The device keeps no responses: a command sent again
is carried out again. So a host MUST NOT send a command again on its own;
when a final response is lost, a host that goes on sends `HELLO` and
reads the state again (section 4.1, *Coming back*). The device does not
check `n` and answers with the same `n`. A host counts `n` on, also after
a `HELLO`, and drops `R` lines of any number but that of the command it
waits for (e.g. the late response to a command it gave up).

**Error codes:** `bad_args`, `unknown_command`, `unsupported` (a capability
missing, `NAME` on a device that cannot store one, `UPDATE BEGIN` over a
link that is not serial, or in `HELLO` a major version the device does not
speak), `no_such_pin`, `pin_cannot` (the pin cannot do that),
`not_configured` (not configured, or a command out of its order), `busy`
(not now, sections 4.7 and 8), `too_long` (over a limit: a name, a value,
an image), `storage` (storing failed), `update_failed`, `no_such_setting`,
`chaos` (a chaos input holds the outputs off, section 4.3). Where more
than one applies and this specification gives no order, the device answers
the first of: `unknown_command`, `unsupported`, `not_configured`,
`bad_args`, then the others in the order of this list. A command answered
`ERR` changes nothing, unless its section says otherwise.

## 3. Transports

| Transport | Details |
| --- | --- |
| **Serial** (USB CDC-ACM or UART) | UART at 115200 baud, 8N1, unless configured otherwise. USB CDC needs no baud rate, but some boards act on it: opening the port at 1200 baud erases an Arduino Due and sends an RP2040 into its bootloader, so a host MUST NOT open a port at 1200 baud. OSRP has no USB vendor or product id of its own: a host recognises the device by `HELLO`. A device sends whether or not DTR is set. The host SHOULD keep DTR and RTS deasserted, since many development boards restart when they change; a host that deasserts them deasserts RTS first: an ESP32's own USB port restarts the chip while only RTS is asserted. Lines that are not OSRP (boot messages, debug output, which a device MAY send as plain text) are dropped as not valid (section 2). |
| **TCP** | Port 7350. Devices announce themselves by mDNS (section 3.1). |
| **Bluetooth LE** | A service with two characteristics that carry a byte stream, on an encrypted link with a bonded host (section 3.2). |

**Connections.** A device can take several connections at once, over TCP
at least two. Without room for another TCP connection or Bluetooth LE link,
it closes the oldest one of that transport that is not active, so that a
half-open TCP connection left by a Wi-Fi break never keeps a host out. A
host keeps one connection to a device at a time.

One connection at a time is *active*: the one of the newest valid `HELLO`
(section 4.1), until `BYE` (section 4.7) or its end (section 4.6). A
valid `HELLO` on any connection makes it the active one, and the
connection active before, if it is another one, ends: the device closes a
TCP connection and disconnects a Bluetooth LE link; a serial link stays
open but is no longer active. The end of the active connection, also by
a `HELLO` that takes over, switches nothing (section 4.6). On a
connection that is not active, the device answers only `HELLO` and drops
every other line unanswered; it sends ticks and events only on the
active connection.

A device MAY switch off its other transports while a connection is active
(e.g. its radios while a host is connected over USB) and switch them on
again after, at once or after a while. A host MUST expect that a device
cannot be reached on every transport.

The device's name for people, on every transport that has one (the mDNS
instance name, the Bluetooth LE GAP device name), is `OSRP <name>` with
the device's `name` (section 4.1), or `OSRP <uid>` while it has none. A
host MUST NOT identify a device by this name, only by its `uid`.

### 3.1 Discovery by mDNS

A device that listens on TCP MUST announce itself by multicast DNS
(RFC 6762) with DNS-based service discovery (RFC 6763), so that hosts find
it on the local network without an address typed in:

- Service type `_osrp._tcp`, on the port it listens on (7350 unless
  configured otherwise).
- Instance name: `OSRP <name>` or `OSRP <uid>` (section 3), or, should
  two share a name, that name with the suffix mDNS adds; host name
  `osrp-<uid>.local` (uid in lower case).
- TXT record, with the same values as `HELLO`: `proto` (e.g. `1.0`), `uid`,
  `board`, `fw`, and `name` if set. Keys that a host does not know are
  ignored; a host MUST NOT rely on the TXT record alone, but checks the
  response to `HELLO` after connecting.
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
  bytes of the `uid` (its hex digits decoded, two per byte), e.g. for
  `7C1F0A93D2E4` the AD bytes `18 21`, the UUID in little-endian order,
  `01 7C 1F 0A 93 D2 E4`.
- **Byte stream.** Both characteristics carry a byte stream of lines. Each
  write and each notification carries at most the negotiated ATT_MTU minus
  3 bytes. Where a piece ends means nothing: a line may span several pieces
  and a piece may hold several lines; the receiver joins the bytes and
  splits them at `\n`.
- **Encryption.** Both characteristics require an encrypted link with a
  bonded host. A host SHOULD subscribe to notifications right after
  connecting, which starts pairing or encryption; the device SHOULD ask for
  security as soon as a link is made. A link counts as a connection
  (section 3) once the host has subscribed on an encrypted link; the device
  drops what is written before that, and SHOULD disconnect a link that
  does not get there within a few seconds.
- **Several links.** A device SHOULD take a second link while one is
  connected, so that a host can come back before the device notices that
  its link broke.
- **Pairing.** The device takes a new bond only while it has none, or
  within a pairing window of at most 2 minutes opened by an action at the
  device itself (e.g. a short press on a button). Outside it, the device
  disconnects a link from a central it has no bond with as soon as it
  finds that out. Bonds are cleared only at the device (e.g. by holding a
  button); the firmware documents both.
- **Finding a device.** Hosts can find devices by scanning for the service
  UUID, tell them apart by the `uid` in the scan response, and check it
  with `HELLO` once connected. A device reports neither in `CAPS` nor in
  `HELLO` that it speaks Bluetooth LE, nor its Bluetooth address, which
  may change with Bluetooth privacy.

## 4. Connection

The examples in this specification leave out the checksums, for reading;
the [test vectors](test-vectors/) have them.

### 4.1 Hello

The host greets the device with `HELLO <major>`, `major` a major version
it speaks, first its highest. `HELLO` is the only greeting; it is answered
on every connection, active or not. A host that wants a certain device
checks the `uid` in the response; at another device it closes the
connection without `BYE`; that switches nothing there (section 4.6).

```
C1 HELLO 1
R1 OK proto=1.0 fw=0.1.0 board=esp32-s3 uid=7C1F0A93D2E4 name="Basement" boot=5D21A7F0 cfg=track2 last=17
```

| Field | Meaning |
| --- | --- |
| `proto` | The device's protocol version, `major.minor`. A device that does not speak the host's major answers `ERR unsupported proto=<its version>`. |
| `fw`, `board` | Firmware version and board, for people: tokens of at most 16 bytes. |
| `uid` | A fixed id of this device (e.g. from the chip): 2–16 upper-case hex digits, an even number of them. |
| `name` | A name people gave it (`NAME`, below), else empty. |
| `boot` | An id of this start of the device, 8 upper-case hex digits, from a true random source (e.g. a hardware random generator), so that it practically never repeats. A changed `boot` means the device restarted: its clock and buffer are new and it has no configuration. |
| `cfg` | The `id` of the configuration in force (section 4.3), or `none`. |
| `last` | The last event sequence number given, `0` before any. |
| `trial` | Only with the capability `update`, and then always: `1` while the firmware running is on trial, else `0` (section 8). |

The device MUST send the fields in the order of this table; the response
MUST fit in 255 bytes.

A *valid `HELLO`* is one the device answers `OK`. It makes its connection
the active one (section 3), and the newest valid `HELLO` always wins: there
is no session, and no host is refused because another one is connected. A
valid `HELLO`

- changes nothing about the device's operation, also when it takes over
  from another connection: its own operation goes on until a configuration
  comes into force (section 4.3), and host operation goes on with the
  configuration in force and the outputs as they are (section 4.6);
- sends no events until the next `START` (section 4.4);
- calls off an update under way before `APPLY` (section 8), while any
  other command under way runs to its end without the rest of its
  response (section 2), and drops a configuration being collected
  (section 4.3).

A `HELLO` the device refuses is answered at once, also while the device
works on a command (section 2); the active connection stays as it was.

**Coming back.** A host treats its connection as broken when it closes, or
when no valid line has come for 3 s (so that TCP can bridge a short Wi-Fi
break). A host that goes on then connects again at once (on the same
transport or another) and sends `HELLO`; when a final response is lost
(section 2) while ticks still arrive, it sends `HELLO` on the same
connection. Either way, if `boot` changed, or `last` is below the last
event the host took in, the device restarted: the host begins afresh
(section 4.4). Otherwise the host reads the state again rather than
sending commands again blindly: it checks `cfg` and, to go on, configures
the device again if it is not the `id` it set (section 4.3), reads the
settings if it shows them (section 4.8) and, if it uses events and
levels, takes in the events with `START` (section 4.4) and, once it has
taken in those up to the `last` of its `HELLO`, reads the levels with
`IO` (section 4.5). It MUST take in these events before it drives an
output away from its `off` level with `OUT`, so that it sees a chaos
input that fired meanwhile; switching off never waits.

`NAME <name>` (a quoted string or a token, section 2) gives the device a
name and stores it: at most 32 bytes of UTF-8, without `"` and `\` (else
`bad_args`), `NAME ""` for none. It answers `OK`, `ERR too_long` for a
longer name, or `ERR storage` if storing fails. A device that cannot store
a name answers `ERR unsupported`. The device's name on its transports
(section 3) follows it.

### 4.2 Capabilities and pins

```
C2 CAPS
R2 CAP io
R2 CAP settings
R2 OK
C3 PINS
R3 PIN 4 GPIO4 in,out,pullup,pulldown
R3 PIN 5 GPIO5 in,out,pullup,pulldown
R3 PIN 46 GPIO46 in
R3 OK
```

`CAP <name> [key=value …]` names one capability; the device lists them in
the order of the table in section 6, others after.
`PIN <pin> <label> <caps>` names one pin, `label` a token without `=` of
at most 16 bytes, `caps` a list of `in`, `out`, `pullup`, `pulldown`
joined by commas, in any order. Pins the device needs for itself (USB,
radio, flash) are not listed.

### 4.3 Configuration (capability `io`)

The host tells the device which pins are inputs and which are outputs. The
configuration is taken as a whole: between `CFG BEGIN` and `CFG END` the
device collects it; `END` checks it and puts it in force. If anything is
wrong, the configuration before stays in force. While a configuration is in
force the device is in host operation (section 1): its own operation does
not run, also while no connection is active (section 4.6).

```
C4 CFG BEGIN
R4 OK
C5 CFG IN 4 pull=up debounce=500
R5 OK
C6 CFG IN 46 debounce=20000
R6 OK
C7 CFG OUT 5 off=L
R7 OK
C8 CFG END id=track2
R8 OK
```

- `CFG IN <pin> [pull=up|down|none] [debounce=<µs>] [chaos=H|L]`: an
  input. Default `pull=none`, `debounce=0` (at most 1000000). How it is
  reported is in section 4.4. With `chaos=<level>` it is a *chaos input*,
  which *fires* when its reported level changes to that level: the device
  at once switches every configured output but those with `chaos=0`
  (below) to its `off` level, and reports the change as `IN` as usual.
  This MUST NOT wait for sending; flash work may hold it up (section 4.6).
  While a chaos input stands at that level, those outputs stay at `off`:
  one already at that level when the configuration comes into force
  switches them off then, and an `OUT` that would drive one of them away
  from `off` is refused with `chaos` (section 4.5). Once no chaos input
  stands at its level, only `OUT` switches them on again while the
  configuration is in force.
- `CFG OUT <pin> off=H|L [chaos=0]`: an output. `off`, which is required
  (else `bad_args`), is the level at which what it drives is off; the
  output takes it when it is new in a configuration, on `BYE`, when
  someone acts at the device while no connection is active (section 4.6)
  and, unless it has `chaos=0`, when a chaos input fires or stands at its
  level (above). With `chaos=0` chaos inputs leave it alone, e.g. a lamp
  (a start light, a yellow light for a pause).
- `CFG END id=<token>`: puts the configuration in force under the `id` the
  host chooses (section 2, *Tokens*; `none` is `bad_args`). The device only
  keeps the `id` and reports it as `cfg` in `HELLO`, so that a host coming
  back knows whether its configuration is still in force. An empty
  configuration is allowed.

The device protects only what it is told: a host SHOULD configure every
output that powers the track, and every button or switch that stops it
as a chaos input.

Rules:

- Each `CFG IN` and `CFG OUT` is answered at once, `OK` or `ERR` with what
  is wrong with that line alone (`bad_args`, also for a field the line
  does not define; `no_such_pin`, `pin_cannot`). A refused line spoils the
  collection, even if a later line names the same pin: `CFG END` then
  answers `ERR` with the code of the first refused line, unless it has a
  fault of its own (e.g. no `id=`), which comes first.
- The last line for a pin counts: a later `CFG IN` or `CFG OUT` for the
  same pin replaces an earlier one.
- `CFG END` without `CFG BEGIN`, and a configuration line outside one, is
  `not_configured`. A `CFG BEGIN` while collecting starts afresh. Other
  commands MAY come between; they leave the collection as it is. After
  `CFG END`, whatever it answers, nothing is being collected; a valid
  `HELLO`, `BYE` and the end of the connection drop what is collected too.

When a configuration comes into force:

- an input whose `pull`, `debounce` and `chaos` stay the same keeps its
  reported level and a change under way; any other input starts at the
  level it reads, which gives no `IN` event (a host can read it with `IO`);
- a pin that already is an output (of the configuration before, or one the
  device's own operation drove) keeps its level, so after `CFG END` a host
  sets the outputs it wants off to `off` with `OUT`; a new output starts
  at its `off` level;
- a pin the configuration leaves out is released as its firmware
  documents (e.g. an input without pull), so wiring SHOULD keep a
  released output safe (e.g. a resistor that holds a relay off).

The configuration stays in force until another one comes into force, the
host says `BYE`, someone acts at the device while no connection is active
(section 4.6), or the device restarts, for whatever reason. The end of the
active connection does not end it. A device starts without one
(`cfg=none`).

### 4.4 Events

```
C9 START
R9 OK first=18
E18 IN 4 L 18350211
E19 IN 4 H 18352874
A19
```

- `START`: start sending events. It answers `OK first=<s>`, `s` the
  number of the first event that follows (`last + 1` when none is
  buffered), then sends the events (*Sending*, below). Above, events 1–17
  were acknowledged before. A host MAY send `START` again: the device then
  answers it anew and sends every buffered event again.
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
- `LOST <count> <time>`: `count` events were dropped because the buffer
  was full (below); `time` is when the device buffered this event. After
  `LOST` a host that uses levels reads `IO` again (section 4.5).
- `KEPT <time>`: the device kept the firmware on trial (section 8).

**Buffer.** The device numbers each event as it buffers it and keeps it
until it is acknowledged; acknowledged events leave the buffer. Events are
buffered whether a connection is active or not. The buffer MUST hold at
least 64 events. When it is full, a new event is dropped: it gets no
number, and the device counts it. As soon as there is room again, the
device buffers `LOST` with that count, before any newer event. The times
of events need not rise with their numbers (an `IN` carries the time of
its first edge). Changes of inputs due at the same instant are buffered by
ascending pin.

**Sending.** After `START` the device sends every buffered event, in
order of its number, and each new one as it is buffered. It sends a
tick (section 4.6) only after every event up to the tick's `last` that it
has to send; so a tick whose `last` is above the last event the host took
in tells the host that events were lost on the way.

**Taking in.**

- The host acknowledges only events it took in, of the `boot` its latest
  `HELLO` reported, and MUST acknowledge at least every 250 ms while
  events arrive. An `A<s>` beyond the last event given acknowledges up to
  that one; an `A` counts also before `START`.
- The host MUST take in every event exactly once and in order of its
  number: it drops numbers it already has and takes no event while an
  earlier one is missing. Events before the `first` of its latest `START`
  were acknowledged and are not missing; so a host that has none of this
  `boot` counts from `first`, as if it had taken in every event before it.
- Once it has sent `START` after its latest `HELLO`, when it sees a gap or
  gets a tick whose `last` is above the last event it took in, the host
  MUST send `START` again, as its next command (a `HELLO` it has to send
  comes first). Gaps and ticks that come before the final response to its
  latest `START` do not count: that `START` asks for them already.

### 4.5 Outputs

```
C10 OUT 5=H
R10 OK
C11 IO
R11 LEVEL 4 H
R11 LEVEL 5 H
R11 LEVEL 46 H
R11 OK
```

`OUT <pin>=H|L …` sets one or more configured outputs at once; every field
after `OUT` is such an argument. It answers the first that applies of
`bad_args` (no pin, a pin twice, a field that is not `<pin>=H|L`),
`no_such_pin`, `not_configured` (not an output of the configuration in
force) and `chaos` (it would drive an output without `chaos=0` away from
`off` while a chaos input stands at its level, section 4.3). Blinking
(e.g. a yellow start light) is the host's doing.

`IO` gives a data line `LEVEL <pin> <level>` for every configured pin, by
ascending pin number: the level an output has, and an input's reported
(debounced) level. With no configuration it answers just `OK`. Events
taken in after an `IO` can be older than its levels; so a host that wants
the levels as they are reads `IO` once it has taken in the events up to
the `last` of its latest `HELLO` (section 4.1).

### 4.6 Ticks, end of the connection and clock

- **Ticks.** The device sends `T <time> <last>` on the active connection at
  least every 250 ms, also while it works on a command that takes long. A
  tick MAY wait behind events that go out before it (section 4.4). The
  host takes `time` as the device clock now and the tick as a sign of
  life; after 3 s without a valid line the connection counts as broken
  (section 4.1).
- **Flash work.** While the device writes or erases flash, it need neither
  send ticks nor react to chaos inputs (section 4.3). Afterwards it reads
  its inputs again as after missed edges (section 4.4), and a chaos input
  then acts; a change that comes and goes within the pause is missed. It
  SHOULD keep such pauses well below the 3 s after which a host gives up.
- **End of the connection.** The active connection *ends* when it breaks
  in a way the device can tell (a TCP connection closed, a Bluetooth LE
  link lost, a serial link gone, e.g. its USB cable pulled) or when a
  valid `HELLO` on another connection takes over (section 3). The outputs
  keep their levels (a chaos input still switches them off, section 4.3)
  and the configuration stays in force, however long no connection is
  active, until someone acts at the device (below); the device goes on
  buffering events. So a host can come back after any break and go on
  (section 4.1). A connection that breaks without the device noticing
  (e.g. a half-open TCP connection after a Wi-Fi break) has not ended: it
  stays active until the device notices that it broke or a `HELLO` takes
  over. Either way a host that crashes, or a connection gone for long,
  leaves the outputs as they are until a chaos input fires or, once the
  device has noticed the end, someone acts at the device; a host whose
  configuration is in force SHOULD therefore say `BYE` whenever it stops
  in order (section 4.7). While the device still counts a connection as
  active (e.g. over USB, where it seldom notices that a host crashed),
  acting at the device does not end host operation: after a chaos input
  fired, the outputs stay off until a host switches them on with `OUT` or
  the device restarts (e.g. switched off and on).
- **Back to its own operation.** On `BYE` (section 4.7), and when someone
  acts at the device while host operation has no active connection, every
  configured output goes to its `off` level (section 4.3), the
  configuration ends (`cfg=none`), and the device runs its own operation
  again, as its firmware says. Which actions count (e.g. a press on a
  chaos button), and what they do, is the firmware's, which documents
  them; a level that merely stays (e.g. a switch left on) is no action.
  An action counts when it begins: a press and its release are one
  action, which counts at the press. A change of a configured input that
  the action makes is buffered as usual before the configuration ends.
  Its own operation MUST NOT drive an output of that configuration away
  from its `off` level until someone acts at the device after the
  configuration ended: the action that ended it switches nothing on. A
  device without an own operation leaves its outputs at `off`. Events
  already buffered stay. Without a configuration, `BYE` and the end of
  the connection change nothing about the own operation.
- **Start.** At power-up and after any restart (e.g. `RESTART`,
  `UPDATE APPLY`, a crash) the device runs its own operation as its
  firmware says, without a configuration (`cfg=none`), with a new `boot`,
  a new clock and an empty buffer. After any restart but a power-up (e.g.
  `RESTART`, a brownout, a crash, a watchdog), where the device can tell,
  its own operation SHOULD keep the outputs that power the track off
  until someone acts at the device, as after `BYE`.
- **Clock.** `PING` answers `OK <time>`, the device clock when the device
  read the command. A device SHOULD answer it at once, so a host may
  compare the device clock with its own: the device read the command
  between the host sending it and the response arriving.

### 4.7 Bye and restart

`BYE` answers `OK`; its connection is no longer active (section 3). With a
configuration in force, the device then switches its outputs off at once,
ends the configuration and goes back to its own operation, which keeps
them off until someone acts at the device (section 4.6); without one,
its operation does not change. It keeps its buffer.

`RESTART` answers `OK`, then the device restarts (section 4.6): a new
`boot`, a new clock, an empty buffer and no configuration. While a
configuration is in force it answers `ERR busy` instead: the host first
ends it with `BYE` and greets the device again. A host SHOULD tell people
when settings wait for a restart. A host that goes on after `RESTART`
connects again. A host that missed the response and finds a new `boot`
does not send `RESTART` again.

### 4.8 Settings (capability `settings`)

Settings are what a firmware lets people choose besides the configuration:
which radios are on, the Wi-Fi network, how bright a lamp is, what the
device's own operation does. The device describes each of its settings,
and a host can show and change them without knowing them beforehand. So a
firmware can add settings without a new version of OSRP and without new
code in hosts. This specification fixes no settings; the keys below
(`radios`, `wifi_ssid`, …) are examples.

```
C12 SETTINGS
R12 SETTING radios set values=wifi,ble value=wifi,ble restart=1 group="Radio" label="Radios"
R12 SETTING wifi_ssid text max=32 value="Basement" restart=1 group="Radio" label="Wi-Fi network"
R12 SETTING wifi_password secret max=63 empty=1 restart=1 group="Radio" label="Wi-Fi password"
R12 SETTING brightness int min=0 max=100 step=10 unit=% value=60 label="LED brightness"
R12 SETTING led_mode enum values=off,steady,blink value=steady label="Status LED"
R12 OK
C13 SET brightness=80
R13 OK
C14 SET wifi_ssid="Track 2"
R14 OK restart=1
```

**Listing.** `SETTINGS [<key>]` gives every setting, or only the one named
(`no_such_setting` if there is none), one data line each, in the order a
host shows them. `SETTING <key> <type> [key=value …]` describes one. The
`key` is 1–32 bytes of `a`–`z`, `0`–`9`, `_` and `.` (a key of another
form is `no_such_setting`); it keeps its meaning in every firmware
version, and a setting whose meaning changes gets a new key. The `type`
decides the fields that belong to it and the values it takes; a device
MUST send the fields of a type in the order of this table:

| Type | Fields | Value |
| --- | --- | --- |
| `bool` | | `0` or `1`. |
| `int` | `min`, `max`, `step` (default 1, at least 1), `unit` (optional token, e.g. `ms`, `%`) | A whole number from −2³¹ to 2³¹−1, from `min` to `max` (`min` ≤ `max`), `min` plus a whole multiple of `step`. |
| `enum` | `values=<a>,<b>,…` | One of `values`. |
| `set` | `values=<a>,<b>,…` | Any of `values`, each once, joined by commas in any order; empty for none. The device gives them in the order of `values`. |
| `text` | `max` (1–64 bytes) | A string of at most `max` bytes of UTF-8, counted without quotes and escapes; may be empty. |
| `secret` | `max` (1–64 bytes) | As `text`, but never sent by the device (section 7). |

Choices in `values` are 1–16 bytes of `a`–`z`, `0`–`9` and `_`, at most 8
per setting. After the fields of its type, a device MUST send these, in
this order (lengths of texts as read, without quotes and escapes):

- `value=<value>`: the value stored (quoted where it is no token). A
  `secret` has `empty=1` or `empty=0` instead, saying only whether one is
  stored.
- `restart=1`: a change takes effect only after the device restarts.
- `pending=1`: the value stored differs from the one in force; it waits for
  a restart.
- `group="…"`: optional, a heading in English, at most 32 bytes. Settings
  with the same group are shown together under it, the groups in the order
  they first come; settings without a group are shown without a heading.
- `label="…"`: what the setting is called, in English, at most 48 bytes.
- `help="…"`: optional, a sentence in English for people, at most 96
  bytes.

A device has at most 64 settings. Each `SETTING` line MUST fit in 255
bytes (section 2) with the longest value the setting can have, as sent
with its escapes, and with `pending=1`, as `R65535 SETTING …` with its
checksum; a device leaves out `help` or shortens its texts until it does,
and MUST NOT offer a setting that still does not fit. A host shows a
setting of a type it does not know with its value as text and does not
offer to change it.

**Language.** Keys and choices are for programs, the texts for people. A
host MAY show texts of its own, e.g. translations, for keys and choices it
knows; otherwise it shows the device's texts and the choices as they are.
A device SHOULD therefore choose choices that people can read (`wifi`,
`ble`).

**Changing.** `SET <key>=<value>` changes one setting, e.g.
`SET brightness=80` or `SET wifi_ssid="Track 2"`; this `key=value` is the
command's one argument (section 2). The device checks the value, stores
it and answers `OK`; the change is in force when the response is sent,
or, for a setting with `restart=1`, after the next restart, and the
response then says `OK restart=1`. Otherwise it answers `ERR` with the
first that applies of: `bad_args` (no argument, or more than one),
`no_such_setting`, `too_long` (a `text` or `secret` over `max`),
`bad_args` (any other value the setting does not take), `storage`
(storing failed).

A setting that only makes sense together with others (e.g. a Wi-Fi network
and its password), or whose change would change the connection (e.g.
which radios are on), MUST have `restart=1`, so that several changes take
effect together and no change cuts the host off in the middle. A host
SHOULD check values against their description before it sends them and,
when a `SET` is refused, set back what it already changed in the same
change.

A device keeps its settings across restarts. Settings may also change at
the device itself or by another host, so settings read before a host's
latest `HELLO` may be stale: a host reads `SETTINGS` again after that
`HELLO` before it shows or changes them. Settings are apart from the
configuration: `cfg` does not cover them.

### 4.9 Conformance

The [session vectors](test-vectors/sessions/) are conversations between a
host and a device, line by line, that both ends test against. Where this
specification and a vector disagree, the vector is wrong.

## 5. Digital tracks (reserved)

A later version may cover digital tracks: a device that recognises cars by
their id at sensors or bridges to a digital central unit. This version
has no rules for them; only these capability names are reserved for it:
`cars` (car ids at sensors), `halt` (stops and releases every car at once)
and `lights` (start lights of the device's own).

## 6. Capabilities

Every device MUST support `HELLO`, `CAPS`, `START`, `PING`, `NAME` (if only
to answer `unsupported`), `RESTART`, `BYE`, acknowledgements (`A`), the
event `LOST` and ticks (`T`).

| Capability | Meaning | Lines |
| --- | --- | --- |
| `io` | configurable inputs and outputs (analog tracks: sensors, relays, buttons, lamps), chaos inputs | `PINS`, `CFG BEGIN/IN/OUT/END`, `IN`, `OUT`, `IO` |
| `settings` | settings the device describes and the host changes (section 4.8) | `SETTINGS`, `SET` |
| `update` | firmware update over a serial link (section 8); `max=<bytes>`; `trial` in `HELLO` | `UPDATE …`, `KEPT` |

A device without `io` has no configuration: it reports `cfg=none`.

Reserved for later versions: `cars`, `halt`, `lights` (section 5),
`car_settings` (speed, brake and fuel per car), `telemetry` (throttle
values, not buffered), `sync_out`/`sync_in` (section 9), `adc`, `pwm`.

## 7. Security

**Trust.** OSRP trusts the network it runs on. A device is meant for the
owner's own network (a home or club Wi-Fi or Ethernet, a USB cable), and
TCP lines are not encrypted. Anyone who reaches the device there can greet
it, and so take it over from its host, switch its outputs or say `BYE`:
such a person can disturb a race, as anyone at the track can by pulling a
plug. OSRP keeps the harm small: a chaos input switches the outputs off in
the device itself (section 4.3), and so does `BYE` (section 4.7). The end
of a connection and a `HELLO` that takes over switch nothing
(section 4.6).

**Bluetooth LE** reaches beyond the owner's rooms, so it takes only bonded
hosts on an encrypted link, and a new bond only while the device has none
or within a pairing window opened at the device (section 3.2). Pairing
without a display or keys on the device ("Just Works") does not protect
against an attacker in the middle while pairing; the pairing window
narrows this to the moments when someone opens it at the device.

**Firmware.** The firmware changes only over a serial link, which needs a
cable at the device (section 8), so that nobody can replace it from afar.
A UART that a radio module bridges (e.g. a Bluetooth or Wi-Fi serial
adapter) counts as a link from afar, as TCP and Bluetooth LE do; the
firmware documents which links it treats as serial.

**Secrets.** A `secret` setting is never sent by the device: not in
`SETTINGS`, not in debug output, not in error texts, not in mDNS. `empty=0`
says only that one is stored. A host MAY set a secret over every
transport; over TCP it crosses the network in the clear, which the trust
in the owner's network covers.

## 8. Firmware update (capability `update`)

The device takes `UPDATE BEGIN` only over a serial link (section 7); over
any other it answers `ERR unsupported`. While a configuration is in force,
it answers `UPDATE BEGIN`, as `RESTART`, with `ERR busy`: the host first
ends it with `BYE` and greets the device again (section 4.7). The device
writes the new image to a second slot and switches only after checking
it; the new firmware then runs *on trial* until the device keeps it, and
until then any restart falls back to the firmware before (below).

An update over a serial link, without a configuration in force:

```
C30 UPDATE BEGIN size=1440 sha256=3f9a…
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

**Long commands.** `UPDATE BEGIN`, `END` and `APPLY` may take a while: one
that needs longer sends `WAIT` first (section 2).

- `BEGIN size=<bytes> sha256=<hex>` begins an update of an image of
  `size` bytes with that SHA-256. `size=0` is `bad_args`, a `size` over
  the `max` of `CAP update` `too_long`. It answers the size of a block,
  `chunk`, small enough that every `DATA` line fits in 255 bytes.
  A `BEGIN` while an update is under way starts afresh; a valid `HELLO`,
  `BYE` and the end of the connection drop an update under way, and a
  host that comes back begins again with `BEGIN`.
- `DATA <offset> <base64>` gives the next block (Base64 of RFC 4648,
  section 4, with padding), in order, each once: `offset` is where the
  block before ended (0 for the first), and the block is `chunk` bytes
  long, the last one up to `size`. Another `offset` or length is
  `bad_args`, a block the device cannot write `storage`.
- `END` checks that every byte came and the SHA-256, and answers
  `ERR update_failed` if not. After `END` answered `OK`, `DATA` and `END`
  are `not_configured`.
- `APPLY`, once `END` answered `OK`, answers `OK`, then the device
  restarts with the new firmware (section 4.6), which has a new `boot`,
  reports its new `fw` in `HELLO` and runs on trial.
- `DATA`, `END` and `APPLY` without an update under way, and `APPLY`
  before `END` answered `OK`, are `not_configured`.

A refused `BEGIN`, `DATA`, `END` or `APPLY` ends an update under way.

**Trial.** A firmware that `UPDATE APPLY` started runs on trial until the
device *keeps* it; `trial` in `HELLO` (section 4.1) says which:

- `trial=1` from the first start of a firmware applied by `UPDATE APPLY`
  until the device keeps it. Until then every restart, whatever its cause
  (power, `RESTART`, a crash), starts the firmware before it again: a new
  `boot` and the `fw` before.
- The device keeps the firmware at the first valid line from the host that
  comes 60 s or more after a valid `HELLO`, on the connection of that
  `HELLO`, which has stayed active since: as it reads that line, before
  carrying it out, whatever it answers. It then buffers the event
  `KEPT <time>` (section 4.4). Its own rule MAY keep it sooner, but only
  after a valid `HELLO`, and then buffers `KEPT` as well. A device that
  cannot run a firmware on trial keeps it at once, reports `trial=0` and
  sends no `KEPT`.
- `trial=0` once the device has kept it, until the next `UPDATE APPLY`; and
  always for a firmware that was not applied so.
- While `trial=1`, a device refuses `UPDATE BEGIN` with `ERR busy`, since
  its other slot still holds the firmware before. A host SHOULD NOT send
  `RESTART` then, unless it wants that firmware back.

A host can check an update like this: after `APPLY` answered `OK` it
connects again, greets the device and sends `START`; a new `boot` with
`trial=1` means the new firmware runs on trial, `trial=0` with the new
`fw` that it was kept at once. The host keeps the connection active,
sends a valid line (e.g. `PING`) a little more than 60 s after its
`HELLO` was answered (e.g. 62 s) and waits for the event `KEPT`: from
then on the new firmware is kept. A `boot` that changes again meanwhile,
or the `fw` before, means the device fell back. No `KEPT` soon after
that line means the device does not keep the firmware as this section
asks; the host reports it rather than waiting longer.

## 9. Several devices

Each device has its own clock. Lap times are exact without matching clocks
as long as a lane's start and finish (and its timing points) are on one
device. To compare times of several devices, a host can match their
clocks with `PING` (section 4.6): the time in the response is when the device
read the command, which lies between the host sending it and the response
arriving. From many such samples, the narrowest weighing most, a host can
work out the offset and drift of every clock against its own. A sync wire
between devices may follow in a later version; its capability names
`sync_out` and `sync_in` are reserved (section 6).

## 10. Example: an analog track with two lanes

Pins 4 and 5 are the lanes' sensors, pin 8 a chaos button, pins 6 and 7
the relays of the lanes' track power, which switch it on at `L`. The device
was running on its own, its firmware having the power on.

```
C1 HELLO 1
R1 OK proto=1.0 fw=0.1.0 board=esp32-s3 uid=3A6B0E52C891 name="" boot=9E04C3B7 cfg=none last=0
C2 CAPS
R2 CAP io
R2 OK
C3 PINS
R3 PIN 4 GPIO4 in,out,pullup,pulldown
R3 PIN 5 GPIO5 in,out,pullup,pulldown
R3 PIN 6 GPIO6 in,out,pullup,pulldown
R3 PIN 7 GPIO7 in,out,pullup,pulldown
R3 PIN 8 GPIO8 in,out,pullup,pulldown
R3 OK
C4 CFG BEGIN
R4 OK
C5 CFG IN 4 pull=up debounce=500
R5 OK
C6 CFG IN 5 pull=up debounce=500
R6 OK
C7 CFG IN 8 pull=up debounce=20000 chaos=L
R7 OK
C8 CFG OUT 6 off=H
R8 OK
C9 CFG OUT 7 off=H
R9 OK
C10 CFG END id=club2
R10 OK
C11 START
R11 OK first=1
C12 OUT 6=L 7=L
R12 OK
T 1520003 0
E1 IN 4 L 1734550
E2 IN 4 H 1741020
A2
T 1770001 2
C13 PING
R13 OK 1803112
```

The `HELLO` left the device's own operation running; `CFG END` ended it.
The outputs 6 and 7 were the relays of the own operation, so they kept
their level when the configuration came into force, and the track stayed
powered throughout. Ticks are shown only from the first after `START`. A
press on the chaos button (pin 8 going to `L`) would switch both relays to
`H` once its 20 ms of debounce have passed and keep them there, refusing
`OUT 6=L 7=L` with `chaos`, until pin 8 is back at `H`; after that only
`OUT` switches them on again. Later, with events up to 38 taken in and
acknowledged, the Wi-Fi drops for a while. The device keeps the relays as
they are, and cars still pass (events 39 and 40). After 3 s without a
valid line the host connects again until it gets through, and greets the
device; however long the break, the power stays on:

```
C41 HELLO 1
R41 OK proto=1.0 fw=0.1.0 board=esp32-s3 uid=3A6B0E52C891 name="" boot=9E04C3B7 cfg=club2 last=40
C42 START
R42 OK first=39
E39 IN 5 L 95120400
E40 IN 5 H 95127730
A40
C43 IO
R43 LEVEL 4 H
R43 LEVEL 5 H
R43 LEVEL 6 L
R43 LEVEL 7 L
R43 LEVEL 8 H
R43 OK
```

The `uid` tells the host that it reached its device, the same `boot` and a
`last` not below 38 that the device did not restart, and `cfg=club2` that
its configuration is still in force. The host takes in the events up to
40, then reads the levels with `IO` (section 4.1): the relays are on, so
it sends no `OUT`.
