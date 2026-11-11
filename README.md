# ipfix-nv

IPFIX is how a router, a switch, a probe or a device with a network
interface reports the flows it has seen: who talked to whom, over which
protocol, how many packets and octets, between which times. It is
specified in [RFC 7011](https://www.rfc-editor.org/rfc/rfc7011) for the
messages and [RFC 7012](https://www.rfc-editor.org/rfc/rfc7012) for the
types of the information elements, and it descends from Cisco NetFlow
version 9 ([RFC 3954](https://www.rfc-editor.org/rfc/rfc3954)), which in
turn follows the fixed-format version 5. This package reads and writes all
three. It is the protocol without a network: a message in a buffer, the
templates a collector keeps, the records decoded by the type of each field,
and an exporter that builds messages. The caller supplies the clock and the
functions that send and receive a UDP datagram or read a TCP or SCTP
stream.

## A collector that decodes a record

An exporter sends a **template** that says which information elements a
record has and how many bytes each takes, and then **data sets** of records
that have no names of their own. A collector keeps the template and uses it
to read the data. The program below builds the first message of RFC 7011
appendix A in its own exporter, hands it to a collector, and reads the
second record. On a board the message is the datagram the interface
received.

```novo
use ipfixmsg
use ipfixexp
use ipfixcol

fn main() [io]
    // The exporter side: observation domain 1, first message sequence 0.
    var exporter = ipfixexp.exporter_new(1, 0)
    var message: Vec[u8; 1500] = Vec.new()
    let _begin = ipfixexp.exporter_begin(var exporter, var message, 1700000000)

    // Template 256: source, destination and next hop address, packet count,
    // octet count, each of four bytes.
    var fields: Vec[ipfixmsg.IpfixField; 24] = Vec.new()
    for id in [8, 12, 15, 2, 1]
        let _p = fields.push(ipfixmsg.field(id, 4, 0))
    let templates = ipfixexp.open_set(var message, 2)
    let _t = ipfixexp.put_template(var message, 256, var fields)
    let _c = ipfixexp.close_set(var message, templates, false)

    // Two flows in a data set of template 256.
    let data = ipfixexp.open_set(var message, 256)
    for flow in [[0xC000020C, 0xC00002FE, 0xC0000201, 5009, 5344385], [0xC000021B, 0xC0000217, 0xC0000202, 748, 388934]]
        for value in flow
            let _w = ipfixexp.put_u32(var message, value)
        ipfixexp.end_record(var exporter)
    let _d = ipfixexp.close_set(var message, data, true)
    let _end = ipfixexp.exporter_end(var exporter, var message)

    // The collector side: transport session 1.
    var collector = ipfixcol.collector_new()
    let fault = ipfixcol.collector_receive(var collector, 1, ipfixcol.IPFIX_TRANSPORT_TCP, 0, var message)
    if fault == ipfixmsg.IPFIX_FAULT_NONE
        var set_at = ipfixmsg.first_set(var message)
        for _ in 0..4
            if set_at >= 0
                let template = ipfixcol.data_template(var collector, 1, var message, set_at)
                if template >= 0
                    var record = ipfixcol.record_first(var message, var collector, template, set_at)
                    for _ in 0..8
                        if record >= 0
                            let packets = ipfixcol.field_value(var message, var collector, template, set_at, record, 3)
                            let octets = ipfixcol.field_value(var message, var collector, template, set_at, record, 4)
                            println("${packets.u} packets, ${octets.u} octets")
                            record = ipfixcol.record_next(var message, var collector, template, set_at, record)
                set_at = ipfixmsg.next_set(var message, set_at)
```

## What IPFIX is

A message is a 16-byte header and a run of **sets**. The header holds the
version (10), the length of the whole message, the export time, a sequence
number and an **observation domain** identifier. A set starts with its
identifier and length. Set 2 holds **template records**, set 3 holds
**options template records**, and a set with an identifier of 256 or more
holds the data records of the template with that identifier.

A template record is a template identifier, a count of fields and a
specifier for each: the identifier of an **information element**, the
length of the field in a data record and, when the top bit of the element
identifier is set, the number of the enterprise that defines the element.
An options template adds a count of **scope fields**, the first fields,
which say what the record describes. A length of 65535 marks a field of
variable length, whose data record carries a length byte in front of it, or
255 and two bytes of length for more than 254. Records in a set are
padded to a multiple of four bytes, and padding shorter than a record is
skipped.

The elements are named by the IANA registry, and the registry gives each
an **abstract data type**: unsigned and signed integers of 8 to 64 bits,
float32 and float64, boolean, macAddress, octetArray, string, the four
date and time types, ipv4Address and ipv6Address, and the lists of RFC
6313. A template may send an integer in fewer bytes than its type: an
unsigned64 packet counter in four bytes is common (the reduced-size
encoding of RFC 7011 section 6.2).

A collector keeps a template for each transport session, observation
domain and template identifier. Over TCP and SCTP an exporter can
**withdraw** a template, or all of them, with a template record of field
count zero; over UDP it repeats its templates and the collector forgets the
ones it has not heard for a while. NetFlow version 9 has the same ideas in
a 20-byte header with a source identifier in place of the domain,
**flowsets** in place of sets and no enterprise elements. NetFlow version 5
has a 24-byte header and 48-byte records and no templates.

| Quantity | Value |
| --- | --- |
| IPFIX message header | 16 bytes: version 10, length, export time, sequence, domain |
| NetFlow version 9 header | 20 bytes: version 9, count, uptime, UNIX seconds, sequence, source id |
| NetFlow version 5 header and record | 24 bytes and 48 bytes, at most 30 records |
| Set header | 4 bytes: identifier and length |
| Template set, options template set | identifiers 2 and 3 (0 and 1 in version 9) |
| First data set identifier | 256 |
| Variable-length marker | field length 65535 |
| Message buffer | 1500 bytes |
| Templates a collector keeps | 8, of up to 24 fields |
| Information elements in the table | 270, the elements 1 to 299 of the registry that have a type |

## Install

```
novo pkg add ipfix-nv
```

## What the package contains

| Module | Contents |
| --- | --- |
| `ipfixmsg` | The message in a `Vec[u8; 1500]`: the three headers, the walk over the sets, the validation of a received message, and the field specifier of a template. |
| `ipfixie` | The IANA information element names and abstract data types, and the decoding of a field into an `IpfixValue` by its type: the integers with reduced-size encoding, the floats, the booleans, the addresses, the four time types and the basicList of RFC 6313. |
| `ipfixcol` | The collector: a table of templates per transport session and observation domain, the template and options template sets of IPFIX and the flowsets of NetFlow version 9, template withdrawal and expiry, and the walk over the records of a data set with fixed and variable-length fields. |
| `ipfixexp` | The exporter: a message built set by set, templates and options templates, data records, withdrawals, and the sequence number of RFC 7011 section 3.1. |
| `nfv5` | The NetFlow version 5 datagram: the header, the record, and a writer for both. |

## How to choose an entry point

**`ipfixcol` is for a program that receives flows.** It reads templates and
data from IPFIX and from NetFlow version 9 with the same calls, and holds
the table in one `IpfixCollector` value.

**`ipfixexp` is for a device that reports flows.** It builds the messages and
keeps the sequence number; the caller decides when to send a template again.

**`ipfixmsg`, `ipfixie` and `nfv5` are for a program that reads or writes single
messages**, such as a capture tool or a test.

## The rules a user needs

1. **The clock is a number, and the caller reads it.** `collector_receive`
   keeps the `now` of each template, and `collector_expire` forgets the
   templates older than an age the caller chooses. The export time in a
   message is a number of seconds the exporter is given.
2. **The caller names the transport session.** `collector_receive` takes a
   number for the connection or the address pair the message came from, and
   two exporters that use the same domain and template identifier never
   share a template. Call `collector_end_session` when a TCP or SCTP
   connection ends, because that withdraws its templates (section 8.1).
3. **A withdrawal does not apply over UDP.** The collector counts it as
   ignored. Over UDP the exporter repeats its templates (section 8.4) and the
   collector expires them.
4. **A template that does not fit is counted and dropped.** The table holds
   8 templates of up to 24 fields; `dropped` says how many records were not
   kept, and a record whose fields are all of length zero is dropped too.
   A template sent again with the same definition is only refreshed; one
   with a different definition replaces it and is counted in `redefined`.
5. **Data before its template is not read.** `data_template` answers -1 and
   the caller skips the set, or keeps the message until the template comes.
6. **A record is found by walking the set.** `record_first` and
   `record_next` visit the records and stop at the padding; `field_value`
   decodes a field by its index in the template and walks the fields before
   it, which is cheap for the 24 a template can have. A record that runs
   past its set ends the walk.
7. **A field is decoded by the type of its element.** The type comes from
   the table for an IANA element and is octetArray for an enterprise element
   or one the table does not hold. `decode_value` takes the type from the
   caller for those. A value with `ok` false has a length its type does not
   allow.
8. **Bytes are named, not copied.** A string, an octet array, an IPv6
   address and a list are an offset into the message and a length, so a
   caller reads them from the buffer it already holds.
9. **An unsigned64 above 2^63 is negative in `u`.** `hi` and `lo` always
   hold its upper and lower 32 bits. A float that is an infinity or a NaN
   has `f` of 0.0 and its bits in `u`.
10. **The sequence number counts data records.** `exporter_end` adds the
    records of the message, counted by `end_record`, to the number the next
    message carries; template sets do not count (section 3.1). NetFlow
    version 9 counts packets instead, and `nf9_sequence` is only read.
11. **A writer that answers false has left a message that is not usable.**
    The writers answer false when the buffer is full. The message built so
    far is discarded.
12. **A message is 1500 bytes at most.** A message from a stream that is
    longer must be dropped by the caller; the buffer cannot hold more.
13. **A reader answers -1 or 0 for what is not there.** An offset is -1
    when the thing is absent, a number read past the end of the message is 0,
    and none of them traps. `validate` tells a message that cannot be used
    from one that can.

## Running on a microcontroller

All five modules are written for a device with no heap allocator, and the
compiler checks that claim on every build. Every function is
`@tier(embedded)` and `@no_alloc`, so none of them reaches the allocator.
Every function performs no input or output and reads no clock, and none
declares an effect.

| What | Size |
| --- | --- |
| A message, `Vec[u8; 1500]` | 1512 bytes of the caller's stack or static storage |
| `IpfixCollector` with 8 templates | 2344 bytes |
| `IpfixTemplate` | 288 bytes |
| `IpfixExporter` | 24 bytes |
| `IpfixValue` | 64 bytes |
| `Nf5Record` | 144 bytes |

A device that only exports needs a message buffer and an exporter. A
collector needs a buffer to receive into and its table.

`tests/embedded_probe.nv` is the claim as a program that either builds or
does not. It exports the first message of RFC 7011 appendix A, collects it,
decodes its three records, withdraws the template, reads a NetFlow version 9
packet through the same collector and builds a NetFlow version 5 datagram,
and prints `PASS: ipfix-embedded`. The image built for
`--target=nrf52-qemu` is 31,864 bytes of flash, of which the program is
21,928 bytes and the runtime and libgcc the rest; the worst-case stack
through a call is 8,776 bytes, and the probe uses no heap.

```bash
cp tests/embedded_probe.nv src/zz_probe_tmp.nv
novo build --target=nrf52-qemu src/zz_probe_tmp.nv
qemu-system-arm -machine mps2-an386 -nographic -semihosting -kernel zz_probe_tmp.elf
rm src/zz_probe_tmp.nv
```

The registry shows `embedded` among the tiers of this package because
every module checks clean at that tier.

## What is not included

- **Sockets, TCP framing and SCTP.** The caller sends and receives the
  datagrams and reads one message at a time from a stream by its length
  field.
- **The Information Element registry beyond element 299.** The table holds
  the elements 1 to 299 with the types of the registry of 2026-09-11;
  elements above 299 and the elements of an enterprise are bytes unless the
  caller passes a type.
- **Sub-template lists and sub-template multi-lists** (RFC 6313) are named
  as a type and their bytes are located, but their contents are not
  decoded. The basicList is decoded.
- **Sequence-number gap detection** in the collector. `ipfix_sequence` and
  `nf9_sequence` are read; comparing them across messages is the caller's.
- **NetFlow version 9 export and the version 9 and 10 field type
  differences** that the registry does not remove: a version 9 field type is
  read as the information element of the same number.
- **Reliability and flow aggregation.** The Exporting Process of RFC 7011
  section 10 and the aggregation of RFC 7015 are not included.

## Related packages

- [dhcpv6-nv](https://novo-lang.org/packages/dhcpv6-nv) and
  [snmp-nv](https://novo-lang.org/packages/snmp-nv) are protocol packages of
  the same shape: a message in a fixed buffer and no socket.
- [ipaddr-nv](https://novo-lang.org/packages/ipaddr-nv) prints addresses as
  text. The addresses here are integers and byte ranges of the message.

## Tests

```bash
novo test tests/ipfix_msg_tests.nv         # the headers, the sets and the faults
novo test tests/ipfix_value_tests.nv       # the element table, the types and the lists
novo test tests/ipfix_collector_tests.nv   # templates, withdrawal, padding and NetFlow 9
novo test tests/ipfix_export_tests.nv      # the exporter, byte for byte, and the sequence rule
novo test tests/ipfix_nf5_tests.nv         # the NetFlow version 5 datagram
bash tests/coverage.sh                     # line coverage over src/, merged across the suites
```

The IPFIX vectors are the encoding examples of RFC 7011 appendix A, one
for each of A.2.1, A.2.2, A.3, A.4.1, A.4.2, A.4.3 and A.4.4, in message
headers whose values are chosen in the tests. The exporter tests rebuild
the examples byte for byte and the collector tests decode them. The table
tests check a sample of elements by name and type and three sums over all
270 entries computed from the IANA registry file. The NetFlow version 9 and
version 5 vectors are written out by hand from RFC 3954 and the version 5
header and record layout, with the field names beside the bytes. No
published capture of IPFIX or NetFlow was found in a form that could be
cited here; the tests do not use one.

## Licence

Apache-2.0. See `LICENSE`.

<!-- docs/writing-a-readme.md is the style guide for this page. -->
