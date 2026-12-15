# OSRP session vectors

Conversations between a host and a device, line by line, that both ends
of OSRP test against. Each `.txt` file here is one conversation. A device
test plays the host's lines to the device and checks every line the
device sends; a host test plays the device's lines to the host and checks
what the host sends and takes in. The specification decides; these files
only show it (section 4.9). Section numbers in the files' comments are
those of the specification.

## Lines of a file

| Line | Meaning |
| --- | --- |
| `# …` | A comment. Empty lines are ignored too. |
| `> <line>` | The host sends `<line>`. |
| `< <line>` | The device sends `<line>`. |
| `>! <line>` | Bytes on the way to the device that a host does not send, given as they are, with a line end added: a wrong checksum, a line without one, one too long, a line of the device's kinds. |
| `<! <line>` | Bytes on the way to the host that a device does not send as OSRP, given as they are, with a line end added: a corrupt copy of a line, a boot message, debug output (plain text, which needs no checksum). |
| `<- <line>` | The device sends `<line>`, but it is lost on the way: the host never gets it. |
| `@<directive> …` | What happens around the lines (below). |

Lines after `>`, `<` and `<-` are written without their checksum; the one
who sends them adds it. Every line a host or device sends MUST carry a
correct checksum. Lines are compared as read (section 2): kind, number
and fields, quoted strings read as their content, so `name=` and
`name=""` are the same. Besides:

- of an `ERR` line only the code and its `key=value` fields are compared,
  not a text after the code;
- the capabilities of a `PIN` line are compared as a set (section 4.2);
- a `key=value` field of a device line whose key this specification does
  not define is left out, since a receiver ignores it (section 2). The keys
  it defines for device lines are `proto`, `fw`, `board`, `uid`, `name`,
  `boot`, `cfg`, `last`, `trial`, `first`, `chunk`, `max`, `min`, `step`,
  `unit`, `values`, `value`, `empty`, `restart`, `pending`, `group`,
  `label` and `help`.

Times are whole microseconds of the device clock, as in the lines.

`boot` is random in a real device (section 4.1). In a file it is the value
the directives give (`@device`, `@restart`), and it stands for the
device's: a device test checks that the device's `boot` is 8 upper-case
hex digits, the same within one start of the device and new after each
restart, and puts the device's value wherever the file has its own; a
host test sends the file's.

## Directives

| Directive | Device test | Host test |
| --- | --- | --- |
| `@for device` / `@for host` / `@for device host` | Which ends test against the file; first in every file. | |
| `@device fw=<v> board=<b> uid=<u> boot=<hex> [no-name] [buffer=<n>] [tcp=<n>] [update=<max>/<chunk>]` | Make the device with this identity and the `boot` of its first start; it has no name stored. It has the capability `io`; `settings` if the file has `@setting` lines; `update` with `update`, as `CAP update max=<max>`, answering `UPDATE BEGIN` with `chunk=<chunk>` (section 8); it then reports `trial`, at first `0`. With `no-name` it cannot store a name (`NAME` is `unsupported`); with `buffer` its buffer holds exactly `n` events (at least 64, section 4.4), else as many as the file ever needs; with `tcp` it has room for exactly `n` TCP connections at once (at least two, section 3), else for as many as the file opens. A test whose device cannot be made so skips the file. The images the files send are no firmware: a test gives the device an updater that takes any image, or skips the files with `update`. | The host is set up for the device with this `uid` (section 4.1). |
| `@pin <pin> <label> <caps>` | The device offers this pin, as `PINS` lists it, in this order. | The test answers `PINS` with it (below). |
| `@setting <key> <type> …` | The device has this setting, described as the line after `SETTING` says, in this order; a `secret` with `empty=1` stores none, with `empty=0` one the file does not show. Settings are stored and stay across restarts. | — |
| `@change <key>=<value> …` | These settings change at the device itself (e.g. by a button), all at once at the clock's time; values as in `SET` (section 4.8). | — |
| `@at <µs>` | The clock moves to `<µs>`, never back (*Time*, below). | The clock runs on until the device clock reads `<µs>` (*Time*, below). |
| `@edge <pin> H\|L <µs>` | The clock moves to `<µs>` as with `@at`, and the pin changes to that level then. Every pin reads `H` until an `@edge` changes it. | As `@at`. |
| `@power-on` | The device powers up at the clock's time; its clock reads that time then, so a file can start the clock where it likes. | — |
| `@restart boot=<hex> [fw=<v>] [cause=power\|other]` | The device restarts with this `boot`: after it answered `RESTART` or `UPDATE APPLY`, the restart that makes; else for `cause`, `power` (switched off and on, the default) or `other` (e.g. a crash or a watchdog, however the test brings it about). `fw` is the firmware it runs afterwards (the one before, if a firmware on trial was not kept, section 8). What it stored stays. The clock starts again at 0. Its TCP connections and Bluetooth LE links are gone; a serial link stays and is no longer active. | The device's connection breaks, and the host does not get through again until the next `@connect`; the device clock starts again at 0 (*Time*, below). |
| `@connect [serial\|tcp\|ble] [<name>]` | A host connects: over a serial link (the default), over TCP, or over Bluetooth LE (bonded, subscribed on an encrypted link). The connection has this name, else `main`; the lines after it are on it. A serial `@connect` while the device's serial link is open (after `@vanish`, a takeover or `@restart`) is that link, opened again by a host. | From now on the host gets through to the device over this transport at its next attempt; how often a host tries is its own. The test waits up to 10 s of the clock for its `HELLO`, and fails if the host connected before this line or still holds another connection. Lines after it are on the new connection. |
| `@use <name>` | The lines after it are on this connection, which is still open. | — |
| `@disconnect [<name>]` | This connection, else the one in use, ends in a way the device can tell (section 4.6): a TCP connection closed, a Bluetooth LE link lost, a serial link gone (e.g. its USB cable pulled). | The connection ends, and the host does not get through again until the next `@connect`. |
| `@vanish [<name>]` | This connection, else the one in use, stops carrying bytes without the device noticing: a half-open TCP connection after a Wi-Fi break, a host on a serial link that crashed or closed its port. What the device still sends on it is lost (`<-` lines). | The connection stops carrying bytes, and the host does not get through again until the next `@connect`. |
| `@silence` | — | The device sends nothing more on this connection, also no ticks, until the next `@connect`, except `<!` lines. |
| `@closed <name>` | The device closes this connection now (section 3). | — |
| `@own <pin> H\|L` | The device's own operation drives this pin at this level now, as its firmware would (e.g. relays it keeps on). A test for a firmware whose own operation cannot do so skips the file. | The output pin has this level (for `IO`). |
| `@act [<pin> H\|L]` | Someone acts at the device (section 4.6), as its firmware documents (e.g. a press on a button), at the clock's time. Without a pin, the action changes no configured input, however the test brings it about. With a pin, the pin, which is also a configured input, goes to that level at the clock's time, and the firmware's action is a press there: `@act 8 L` presses a button that pulls pin 8 low, `@act 8 H` releases it. A test for a firmware without such an action skips the file. | — |
| `@out <pin> H\|L\|-` | The output pin has this level now; `-`: the pin is released as its firmware documents (section 4.3), its level not checked. | — |
| `@flash <µs>` | From now on, the flash work (section 4.6) of each `NAME`, `SET`, `UPDATE BEGIN` and `UPDATE DATA` takes this long, from reading the command on: one pause, a step that cannot be broken off, at whose end the response follows. During the pause the device reads lines as section 2 says: it takes `A` at once, answers a refused `HELLO` at once, drops other `C` lines unanswered and answers a valid `HELLO` at the end of the pause; a first line that would come more than 1 s after its command is a `WAIT`. Section 4.6 lets the device send no ticks, see no input edges and leave chaos inputs alone during the pause: the test checks no ticks and no outputs then, and a device that sees the edges a file gives during a pause skips that file. A test that cannot bring the pause about skips the file. | — |
| `@keep` | The firmware's own rule keeps the firmware on trial now (section 8), however the test brings it about. A test for a firmware without such a rule skips the file. | — |
| `@taken <s> …` | — | The host has taken in exactly these events, unknown ones included, by number, in this order, since the file began. |
| `@end` | — | The host closes the connection without sending anything more; the file ends. |

## Own operation

At power-up, after any restart and after a configuration ends, the device
runs its own operation, which is the firmware's business (section 4.6).
A device test checks outputs only while a configuration is in force,
and after one ends only what the specification says: a `BYE` or an action
leaves every output of that configuration at its `off` level until
someone acts at the device again, and what that next action does is the
firmware's. A file that needs the own operation to drive a pin says so
with `@own`; the specification then says when that level stays (e.g. a
`BYE` without a configuration changes nothing, section 4.6).

The files take a firmware on trial to be kept by the rule of section 8 (a
line 60 s or more after a `HELLO`), but for `@keep`; a test switches off
any rule of the firmware's own that keeps it sooner, or skips the files
with `update`, as it does for a device that cannot run a firmware on
trial.

## Playing a file to a device

The test makes the device with `@device`, `@pin` and `@setting` and plays
the file line by line.

**Time.** The device clock moves only forward, and only to the times the
file names (`@at`, `@edge`; `@power-on` and `@restart` set it): from one
time named to the next in steps of at most 1 ms, the last step ending on
the time named. At each step the device does what is due by then, as if
its clock read the step's time. The `>` and `>!` lines and the other
directives act at the time named last. Work takes none of the clock but
for `@flash`. Nothing a file shows depends on the steps: every line but a
tick that the device sends falls on a time the file names, and events it
buffers in between come in an order that the steps do not change.

**Lines.** After each `>` or `>!` line and each directive, everything the
device sends until the next one must be exactly the `<` and `<-` lines
that follow it, in order, each on the connection it is written on (the
one in use). So a directive without `<` lines after it checks that the
device sends nothing then (e.g. `@at 2000579`, one microsecond before a
debounce time is over). Likewise the connections the device closes then
must be exactly those the `@closed` lines after it name, but those a
`@disconnect` ended and the TCP and Bluetooth LE connections a `@restart`
ended. `<!` lines are skipped. A line that begins with `C`, `R`, `E` or
`A` and a digit, or with `T` and a space, is an OSRP line and must carry a
correct checksum; any other the device sends is plain text (section 3)
and left out.

**Responses.** The first line of every response must come within 1 s of
the command (section 2), a `WAIT` counting as that line. Otherwise `WAIT`
lines are left out of the comparison, both the device's and the file's,
since a device may send one also where it needs none. `KEPT` (section 8)
is buffered as the device reads the line that keeps the firmware, before
it carries that line out: after `START`, the file has the `KEPT` event
before that line's response.

**Ticks** are left out of the comparison, and so are `< T` lines in the
file, but the test checks every tick the device sends: only on the active
connection, with the device clock of the step and the last event sequence
number given, and, once `START` was answered on that connection, only
after every event up to its `last` that the device still holds has been
sent there. After each step, while a connection is active and outside a
pause for flash work, less than 250 ms have passed since the latest of
the tick before on that connection, the `HELLO` that made it active and
the end of such a pause: the device sends a tick at the first step at
which 250 ms have passed.

## Playing a file to a host

A file for hosts has one connection at a time. The test plays the device:
it sends each `<` and `<!` line once the lines before it are through,
adds checksums, and checks the host's lines against the `>` lines; `<-`
and `>!` lines are skipped. The files show a host that uses events and
levels (sections 4.1 and 4.4), but `settings-host.txt`, whose host only
shows and changes settings.

**Time.** The host runs on the test's clock: a simulated clock the test
gives it, or real time. The device clock, which the file's times are,
counts the test's clock since the file began, but for two things during
which the host's time runs on: it starts again at 0 with each
`@restart`, and it stands still while the test waits for the host to get
through after `@connect`, so the times after `@connect` count from the
host's `HELLO`. Before the first `@connect` the device clock is set to the
times named, not waited for. After it, `@at` and `@edge` let the clock run
on until the device clock reads their time, and with it the host's timers
(its 3 s, its acknowledgements, its attempts to connect); a time the
device clock has passed already is no wait. The test sends
each `<` and `<!` line at once when it comes to it. Each `>` line is met
once the host has done what it stands for: sent that command, or what the
list below says for acknowledgements and the commands left to it. The
test lets the clock run until then, at most 1 s (for the `HELLO` after
`@connect`, 10 s); a `>` line after `@at` or `@edge` must not be met
before that time.

**Ticks.** While a connection is active, from the `HELLO` that made it
so, and not after `@silence`, the test sends a tick every 250 ms of the
clock, besides the file's `< T` lines, with the device clock and the highest
event number the host has been shown since the device last started: by
the `HELLO` response, a `<` event line or a `< T` line of the file, not by
`<!` lines. So a lost event (`<-`) shows only through the file's own
lines.

A host has its own ways within the specification, so the test allows
them:

- **Command numbers.** The host chooses them; on one connection each is
  the one before plus one (section 2). A `C<n>` of the file stands for the
  number the host used for that command, and the file's `R<n>` lines are
  sent with it. Numbers are matched afresh after each `@connect`.
- **Acknowledgements.** An `A<s>` of the file is met once the host has
  acknowledged at least up to `s`. The host's own `A` lines may come at
  any time, but never for an event the test has not sent it.
- **Commands left to the host.** `PING`, `IO` and `OUT` are the host's to
  send when it wants, also where the file has none, and so are `CAPS` and
  `PINS` where the file has none. The test answers them at once, in full,
  as the device would: `PING` with the device clock; `IO` with the
  configuration's pins, an input at the level its latest `IN` event sent
  (else `H`), an output at the level the host's latest `OUT` set (else
  `@own`, else its `off` level); `OUT` with `OK`; `CAPS` and `PINS` as the
  file answers them (with the final `OK`), else from `@device` and `@pin`.
  The file's `PING` lines are skipped with their responses, and the
  file's responses to `IO` and `OUT` are not sent either, since the test
  answers those commands itself whenever they come. A file's `IO`
  is met once the host has read `IO` since the last event the test sent it
  (as after `LOST` and on coming back, sections 4.1 and 4.4); the test
  checks that the file's response matches its own. A file's `OUT` is met
  once the outputs have those levels. When the test comes to that line, it
  sets the host up to want those it switches on, which is the host's own
  business, while those it switches off after `CFG END` the host must set
  by itself (section 4.3). The
  test fails a host that drives an output away from its `off` level before
  it has taken in the events up to the `last` of its latest `HELLO` after
  `START` (section 4.1), or sets a pin that is not an output of its
  configuration.
- **Configuration.** Between `CFG BEGIN` and `CFG END` the host may send
  the file's lines in any order, with their fields in any order and
  defaults left out or given. It may choose its own `id`: the test puts it
  in place of the file's wherever the device reports it later (`cfg=`).
- **Gaps.** After a gap in the events, `START` must be the host's next
  command (section 4.4).

A host test also sets the host up for the configuration the file sends;
how is the host's own business. A command the host sends that the file
does not have, and that is not left to it, fails the test, up to the
file's last line; nothing after that is checked.

## Files

| File | For | What it shows |
| --- | --- | --- |
| [`hello.txt`](hello.txt) | device | `HELLO`: its fields, major versions, a refused `HELLO` answered at once, connections not yet active |
| [`commands.txt`](commands.txt) | device | `CAPS`, `PINS`, `PING`, unknown commands, capabilities missing, fields ignored or refused, quoted fields, lines dropped, a command sent again |
| [`name.txt`](name.txt) | device | `NAME`: lengths in bytes, refusals and their order, a name stored across a restart |
| [`config.txt`](config.txt) | device | `CFG`: collecting, a spoiled collection, starting afresh, the order of codes, ids, the last line for a pin, an empty configuration |
| [`reconfig.txt`](reconfig.txt) | device | One configuration after another: inputs kept or read anew, outputs kept, new ones at `off`, pins released |
| [`setup.txt`](setup.txt) | device, host | Outputs the own operation had on keep their level; the host sets those it wants off after `CFG END` |
| [`outputs.txt`](outputs.txt) | device | `OUT` and `IO`, the order of codes |
| [`chaos.txt`](chaos.txt) | device | Chaos inputs: a button and a switch, two standing at once, `chaos=0`, `ERR chaos`, a configuration while one stands |
| [`debounce.txt`](debounce.txt) | device | Debouncing, the time of the first edge, changes due at the same instant, event times that do not rise with their numbers |
| [`flash.txt`](flash.txt) | device | A pause for flash work: edges missed, inputs read again, a chaos input acting after it |
| [`start.txt`](start.txt) | device | `START`, `first`, sending again, `A` before `START` and beyond `last` |
| [`gap.txt`](gap.txt) | device, host | Events lost or corrupt, ticks showing a lost event, `START` again, duplicates dropped |
| [`crossing.txt`](crossing.txt) | host | Ticks and events between and before the lines of a response |
| [`echo.txt`](echo.txt) | device, host | Lines not valid for their receiver: echoes, plain text, bad checksums, lines too long |
| [`buffer.txt`](buffer.txt) | device, host | A full buffer, `LOST`, `IO` after it |
| [`takeover.txt`](takeover.txt) | device | A `HELLO` on another connection takes over and switches nothing |
| [`tcp-room.txt`](tcp-room.txt) | device | No room for another TCP connection: the oldest one not active is closed |
| [`break.txt`](break.txt) | device, host | The connection ends; the host comes back and goes on |
| [`halfopen.txt`](halfopen.txt) | device | A connection gone without the device noticing; chaos while it lasts |
| [`action.txt`](action.txt) | device | Acting at the device with and without an active connection |
| [`action-press.txt`](action-press.txt) | device | An action that is a press at a configured input |
| [`bye.txt`](bye.txt) | device | `BYE` with a configuration |
| [`bye-own.txt`](bye-own.txt) | device | `BYE` without a configuration leaves the own operation alone |
| [`restart.txt`](restart.txt) | device | `RESTART`: `busy` in host operation, a new start |
| [`afresh.txt`](afresh.txt) | host | A new `boot`, or a `last` below the events taken in: beginning afresh |
| [`stateless.txt`](stateless.txt) | host | A host without state counts from `first` |
| [`long-command.txt`](long-command.txt) | device | `WAIT`; lines during a long command; `HELLO` during it, also on another connection |
| [`lost-response.txt`](lost-response.txt) | host | Responses lost: `HELLO` after 3 s, nothing sent again; `WAIT` |
| [`silence.txt`](silence.txt) | host | No valid line for 3 s: the host connects again, one connection at a time |
| [`wrong-device.txt`](wrong-device.txt) | host | Another device answers: the host leaves without `BYE` |
| [`unknown.txt`](unknown.txt) | host | What a host ignores, unknown events it acknowledges, event times that do not rise |
| [`refused.txt`](refused.txt) | device | A command answered `ERR` changes nothing |
| [`settings.txt`](settings.txt) | device | `SETTINGS` and `SET`, `restart=1` and `pending=1`, changes at the device |
| [`settings-refused.txt`](settings-refused.txt) | device | `SET` refused, the order of codes |
| [`settings-host.txt`](settings-host.txt) | device, host | A host reads the settings again after each `HELLO`, also after a lost `OK` |
| [`update.txt`](update.txt) | device | A firmware update over a serial link, the trial and `KEPT` |
| [`update-refused.txt`](update-refused.txt) | device | Updates refused, and what ends an update under way |
| [`update-trial.txt`](update-trial.txt) | device | Which line keeps a firmware on trial |
| [`update-own-rule.txt`](update-own-rule.txt) | device | `KEPT` also when the firmware's own rule keeps it |
| [`update-fallback.txt`](update-fallback.txt) | device | Restarts during the trial fall back; after `KEPT` they do not |
| [`example.txt`](example.txt) | device, host | The example of section 10, line by line |
