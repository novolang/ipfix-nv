# Changelog

All notable changes to ipfix-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.2 — 2026-11-29

### Changed

- A floating-point information element is read with `float.from_bits32` and `float.from_bits`, and a signed integer is sign-extended with `bits.sign_extend`.  The private power-of-two loop and the two bit-assembling routines are replaced; an infinity or a not-a-number still reads as 0.0, as a test before the call.  The device image of the embedded probe is 2,656 bytes smaller.  No signature of the package changed.
- The toolchain floor is 0.26.3, the release that has these calls.

## 0.1.1

### Changed

- The README program calls the exporter functions (`exporter_begin`, `put_template`, `close_set`, `put_u32`, `exporter_end`) without a binding.  The `push` of the template fields keeps `let _ =` and carries a comment that says the five fields fit the list.  No signature of the package changed.

## 0.1.0

First release.

### Added

- The IPFIX message of RFC 7011 in a 1500-byte buffer: the header, the
  sets, the template and options template records with enterprise
  information elements, data sets with fixed-length and variable-length
  fields in the one-byte and three-byte forms, the padding rule, and the
  validation of a received message.
- A collector that keeps templates per transport session, observation
  domain and template identifier; takes the Template Sets and Options
  Template Sets of IPFIX and the template flowsets of NetFlow version 9
  (RFC 3954); applies template withdrawal (RFC 7011 section 8.1) over TCP
  and SCTP, with the all-templates forms; refreshes, redefines and expires
  templates; and walks the records of a data set.
- The decoding of a field by the abstract data type of its information
  element (RFC 7012): unsigned and signed integers with the reduced-size
  encoding, float32 and float64, boolean, macAddress, octetArray, string,
  the four date and time types with NTP conversion, ipv4Address,
  ipv6Address, and the basicList of RFC 6313.
- The IANA information element names and types for the 270 elements from 1
  to 299 that have a type, from the registry of 2026-09-11.
- An exporter that builds templates, options templates, data records and
  withdrawals, and keeps the sequence number of RFC 7011 section 3.1,
  which counts data records and wraps at 2^32.
- The NetFlow version 5 datagram: the 24-byte header, the 48-byte record,
  a reader and a writer.
- `tests/embedded_probe.nv`, an exporter and a collector run through the
  first message of RFC 7011 appendix A, a withdrawal, a NetFlow version 9
  packet and a version 5 datagram on a Cortex-M4 under QEMU. The image for
  `--target=nrf52-qemu` is 31,864 bytes of flash, of which the program is
  21,928 bytes and the runtime and libgcc the rest; the probe uses no heap.

### Not included

- Sockets, stream framing and SCTP.
- Information elements above 299 in the table, and the contents of
  subTemplateList and subTemplateMultiList.
- Sequence-number gap detection, NetFlow version 9 export, and the
  aggregation of RFC 7015.

This release requires novo 0.24.1 or later.
