# OSRP test vectors

Licensed under the [MIT License](../LICENSE), as the specification.

Both ends of OSRP test against these files, so that hosts and devices
written in different languages agree. The [specification](../README.md)
decides; where a vector disagrees with it, the vector is wrong
(section 4.9).

- [`crc.tsv`](crc.tsv): texts and their CRC-16/CCITT-FALSE checksums
  (section 2).
- [`lines.tsv`](lines.tsv): lines that must be read, with their parts, and
  lines that must be dropped, with the reason (section 2). Each is read by
  the end that receives its kind; bytes that cannot stand in a TSV file,
  such as a `\r` before the line end, are written as `{HH}`.
- [`sessions/`](sessions/): whole conversations between a host and a
  device, one per file, which devices and hosts play; the format, the
  rules for playing them and a list of the files are in its
  [README](sessions/README.md).

The format of each `.tsv` file is described in its comment lines (`#`).
