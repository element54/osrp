# OSRP session vectors

Conversations between a host and a device, line by line, that both ends
of OSRP test against. Each `.txt` file here is one conversation. A device
test plays the host's lines to the device and checks every line it answers;
a host test plays the device's lines to the host and checks what the host
sends and takes in. The specification decides; these files only show it.

## Lines of a file

| Line | Meaning |
| --- | --- |
| `# …` | A comment. Empty lines are ignored too. |
| `> <line>` | The host sends `<line>`. |
| `< <line>` | The device sends `<line>`. |
| `>! <line>` | Bytes on the way to the device that a host does not send: given as they are, e.g. a wrong checksum or a line without one. |
| `<! <line>` | Bytes on the way to the host that a device does not send: given as they are, e.g. a corrupt copy or a boot message. |
| `<- <line>` | The device sends `<line>`, but it is lost on the way: the host never gets it. |
| `@<directive> …` | What happens around the lines (below). |

Lines after `>`, `<` and `<-` are written without their checksum; the one
who sends them adds it. They are compared as read (section 2): kind, number
and fields, quoted strings unquoted. So `name=` and `name=""` are the same.
The text an `ERR` line may carry after its code is not compared.
Every line a host or device sends MUST carry a correct checksum.

The `session=` of a `HELLO` response is random (section 4.1), so the file's
value stands for the device's: a device test checks that it is 16
upper-case hex digits, new where the file's value is new and the same
where the file's is the same within one start of the device, and puts the device's value wherever the
file uses its value later (`resume=`); a host test sends the file's.

## Directives

| Directive | Device test | Host test |
| --- | --- | --- |
| `@for device` / `@for host` / `@for device host` | Which ends test against the file; first in every file. | |
| `@device fw=<v> board=<b> uid=<u> boot=<hex> [persist] [buffer=<n>] [update=<max>/<chunk>]` | Make the device with this identity; with `persist` it can store its configuration and name; with `buffer` its buffer holds `n` events (at least 256, section 4.4); with `update` it has the capability `update` with `max=<max>` and answers `UPDATE BEGIN` with `chunk=<chunk>` (section 8), and reports `trial`, at first `0`. It starts without a key (section 7.2). | — |
| `@pin <id> <label> <caps>` | The device offers this pin, as `PINS` lists it, in this order. | — |
| `@setting <key> <type> …` | The device has this setting (capability `settings`), as `SETTINGS` lists it at first, in this order; stored settings stay across restarts. | — |
| `@change <key>=<value> …` | These settings change at the device itself (e.g. by a button), all at once at the clock's time; values as in `SET` (section 4.8), an empty one clears a secret. | — |
| `@nonce <hex>` | The device gives this nonce at the next `AUTH hmac` (section 7.1), instead of a random one. | — |
| `@level <pin> H\|L` | The pin reads this level from now on, as if it changed at the clock's time. Every pin reads `H` unless set. | — |
| `@at <µs>` | The device clock moves to `<µs>` (never back) and the device does what is due then. | The device clock moves to `<µs>`. |
| `@edge <pin> H\|L <µs>` | The clock moves to `<µs>` and the pin changes to that level then. | The clock moves to `<µs>`. |
| `@power-on` | The device powers up at the clock's time; its clock reads that time then, so a file can start the clock where it likes. | — |
| `@restart boot=<hex> [fw=<v>]` | The device loses power and powers up again with this `boot`, or, after it answered `RESTART` or `UPDATE APPLY`, restarts so, with `fw` the firmware it now runs (the firmware before, if the one on trial was not kept, section 8); what it stored stays. The clock starts again at 0. | The clock starts again at 0. |
| `@connect [tcp\|ble] [<name>]` | A host connects: over TCP, over Bluetooth LE (bonded, subscribed on an encrypted link), else over a serial link. The connection has this name, else `main`; the `>` and `<` lines after it are on it. | The host gets a working connection (again). |
| `@use <name>` | The `>` and `<` lines after it are on this connection, which is still open. | — |
| `@disconnect [<name>]` | The host on this connection, else on the one in use, goes away; what the device still sends on it is lost and not compared (a device cannot tell on a serial link: a serial `@connect` after it is the same connection to the device). | The connection breaks. |
| `@closed <name>` | The device has ended this connection, a TCP or Bluetooth LE one (section 3). | — |
| `@out <pin> H\|L` | The output pin has this level now. | — |
| `@corrupt-image` | The firmware image the device has written changes, as if its flash failed (section 8). | — |
| `@keep` | The device keeps the firmware it runs on trial now, as its own rule would (section 8): `trial` is `0` from then on. A test brings this about by whatever means the device offers it. | — |
| `@taken <s> …` | — | The host has taken in exactly these events, by number, in this order, since the file began. |
| `@end` | — | The host does not continue the session (it ends the connection, or begins a new session once the device has none, after its own `BYE` if the session still exists); the file ends. |

## Playing a file to a device

The test sends each `>` and `>!` line at the clock's time and does what
each directive says; the device acts only at the times the clock is moved
to. After each `>` or `>!` line and each directive, everything the device
sends until the next one must be exactly the `<` and `<-` lines that
follow it, in order, each on the connection it is written on. So a
directive without `<` lines after it checks that the device sends nothing
then (e.g. `@at 2000579` one microsecond before a debounce time is over).
`T` and `L` lines from the device are left out of the comparison, and so
are `< T` and `< L` lines in the file. `<!` lines are skipped.

## Playing a file to a host

A file for hosts has one connection at a time. The test plays the device:
it sends each `<` and `<!` line once the lines before it are through, adds
checksums, and checks the host's lines against the `>` lines; `<-` and
`>!` lines are skipped. A host has its own ways
within the specification, so the test allows them:

- **Command numbers.** The host chooses them. A `C<n>` of the file stands
  for the number the host used for that command, and the file's `R<n>`
  lines are sent with it. Numbers are matched afresh after each
  `@connect`.
- **Acknowledgements.** An `A<s>` of the file means the host has
  acknowledged at least up to `s` by then; the host's own `A` lines may
  come at any time.
- **Commands left to the host.** `PING`, `TIME`, `OUT` and `RELEASE` are
  the host's to send when it wants: the test answers them whenever they
  come (`OK <clock>` to `PING` and `TIME`, `OK` to the others) and skips
  such commands of the file together with their responses. `CAPS` and
  `PINS` sent again are answered as the file answered them last. `INFO`
  is answered whenever it comes, with the other fields as the file's last
  `HELLO` response since the last `@power-on` or `@restart` gave them
  (before any, from `@device` and the `boot` of `@restart`, with
  `proto=1.0`, an empty name, `conn=0` and `safe=1`), and with `held=1`
  from the first `HELLO` the file answers `OK` until the next `BYE`,
  `@power-on`, `@restart` or a clock 60 s past the host's last line that
  counts (section 2), else `held=0`. (It does not follow `safe` past that
  response.)
- **Configuration.** Between `CFG BEGIN` and `CFG END` the host may send
  the file's lines in any order. The test then answers `CFG END` with the
  `cfg` of the lines as the host sent them (section 4.3), and puts it in
  place of the file's wherever the device reports it later (`cfg=`). A
  host MAY leave out a configuration the device already has (section 4.3),
  and MAY send it again.
- **Ticks.** The test sends a `T` line with the clock now at least every
  200 ms of real time, besides any `< T` line of the file, so the host
  never finds the device silent.

A host test also needs the host set up for the configuration the file
sends; how is the host's own business.
