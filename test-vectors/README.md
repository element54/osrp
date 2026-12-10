# OSRP test vectors

Dedicated to the public domain under [CC0 1.0](LICENSE).

Both ends of OSRP test their line handling against these files, so that
hosts and devices written in different languages agree:

- [`crc.tsv`](crc.tsv): texts and their CRC-16/CCITT-FALSE checksums.
- [`lines.tsv`](lines.tsv): lines that must be read, with their parts, and
  lines that must be refused, with the reason.
- [`sessions/`](sessions/): whole conversations between a host and a
  device, which devices and hosts play; the format is in its
  [README](sessions/README.md).

The format of each `.tsv` file is described in its comment lines (`#`).
