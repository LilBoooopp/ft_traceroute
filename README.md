*This project has been created as part of the 42 curriculum by cbopp*

# ft_traceroute

A from-scratch reimplementation of `traceroute` in C, using raw sockets and ICMP.
It maps the path packets take to a host by printing every router along the way
and the round-trip time to each one.

```
$ sudo ./ft_traceroute 8.8.8.8
ft_traceroute to 8.8.8.8 (8.8.8.8), 30 hops max
 1   192.168.1.1  0.512 ms  0.401 ms  0.389 ms
 2   10.0.0.1  4.120 ms  3.987 ms  4.002 ms
 3   *  *  *
 4   8.8.8.8  12.311 ms  12.104 ms  12.257 ms
```
*(example output, addresses vary by network)*

## Description

Every IP packet carries a **TTL** (Time To Live) field. Each router that forwards
the packet decrements it, and when it reaches 0 the router drops the packet and
sends back an **ICMP Time Exceeded** message, revealing its own address.

`ft_traceroute` exploits this: it sends probes with TTL = 1, 2, 3, ... Probe *N*
expires at the *N*th router, which answers with Time Exceeded. When the probe
finally reaches the destination, the host answers with an **ICMP Echo Reply**
and the trace stops.

```
 you ──TTL=1──▶ router 1  ✗ ──▶ "Time Exceeded" from router 1
 you ──TTL=2──▶ router 1 ──▶ router 2  ✗ ──▶ "Time Exceeded" from router 2
 you ──TTL=3──▶ router 1 ──▶ router 2 ──▶ target ──▶ "Echo Reply"  (done)
```

The reference implementation is `traceroute` from GNU inetutils-2.0. Unlike its
default UDP probes, `ft_traceroute` sends ICMP Echo Requests (the equivalent of
`traceroute -I`).

## Instructions

### Requirements

- Linux
- `cc` and `make`
- Root privileges (or `CAP_NET_RAW`) to open a raw socket

### Build

```sh
make          # build ft_traceroute
make bonus    # same binary, bonus options included
make clean    # remove object files
make fclean   # remove object files and binary
make re       # rebuild from scratch
```

### Usage

```sh
sudo ./ft_traceroute [options] <host>
```

`<host>` is an IPv4 address or a hostname.

To run without `sudo`, give the binary the raw-socket capability once:

```sh
sudo setcap cap_net_raw+ep ./ft_traceroute
./ft_traceroute 8.8.8.8
```

The capability is stored on the file itself, so it must be set again after every
rebuild (`make re`, `make fclean`). Remove it with `sudo setcap -r ./ft_traceroute`.

| Option | Description | Default | Range |
|---|---|---|---|
| `--help` | Print usage and exit | | |
| `-m max_hops` | Maximum TTL to probe | 30 | 1–255 |
| `-q nqueries` | Probes sent per hop | 3 | 1–10 |
| `-f first_ttl` | TTL of the first probe | 1 | 1–max_hops |
| `-w waittime` | Seconds to wait for each reply | 3 | 1–60 |
| `-t tos` | IP Type of Service byte | 0 | 0–255 |
| `-s src_addr` | Source address to send from | auto | |

Examples:

```sh
sudo ./ft_traceroute google.com
sudo ./ft_traceroute -m 10 -q 1 -w 1 1.1.1.1
sudo ./ft_traceroute -f 5 8.8.8.8
```

### Reading the output

- Each line is one hop (one TTL value).
- The address is printed once per hop, and again only if a later probe on the
  same hop is answered by a different router (load balancing).
- Each time is the round-trip time of one probe, in milliseconds.
- `*` means no reply arrived within `waittime`. The router may not send ICMP,
  may rate-limit it, or a firewall may drop it.

## How it works

1. **Argument parsing.** Options are validated against their ranges. Invalid
   values, unknown options, or extra arguments exit with an error.
2. **Resolution.** `getaddrinfo()` resolves the host to an IPv4 address.
3. **Socket.** `socket(AF_INET, SOCK_RAW, IPPROTO_ICMP)`. The kernel builds the
   IP header for outgoing packets, but incoming packets arrive with their full
   IP header attached.
4. **Probe.** For each probe, the TTL and TOS are set with `setsockopt()`, and an
   ICMP Echo Request is sent. Its identifier is the process ID and its sequence
   number is unique per probe. The ICMP checksum is the one's complement of the
   one's complement sum of the header's 16-bit words.
5. **Reply matching.** A raw ICMP socket receives *all* ICMP traffic on the
   machine, so every packet is filtered:
   - **Time Exceeded / Destination Unreachable** messages quote the original IP
     header plus the first 8 bytes of the probe. The quoted ICMP header is
     parsed to check that its identifier and sequence number match.
   - **Echo Reply** messages are checked directly for identifier and sequence.
   - Truncated packets and anything else are ignored.
6. **Timing.** `gettimeofday()` is taken before sending and after receiving.
   `SO_RCVTIMEO` bounds each wait, and a probe is marked `*` once `waittime`
   has elapsed.
7. **Termination.** The trace stops when the destination answers, or after
   `max_hops`.

## Project structure

```
.
├── Makefile
├── include/
│   └── ft_traceroute.h   # t_args options struct, defaults
└── src/
    └── main.c            # parsing, resolution, probing, reply matching
```

## Limitations

- IPv4 only.
- ICMP probes only (no UDP or TCP methods), so hosts that block ICMP Echo will
  show `*` until `max_hops`.
- Addresses are not reverse-resolved to hostnames.
- When unrelated ICMP traffic arrives during a wait, a probe can wait somewhat
  longer than `waittime` before being marked `*`.
- Under VirtualBox NAT networking, intermediate hops are often hidden. Use a
  bridged adapter to see the real path.

## Resources

- [RFC 791 – Internet Protocol](https://www.rfc-editor.org/rfc/rfc791): IP header, TTL
- [RFC 792 – Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792): Echo, Time Exceeded, Destination Unreachable formats
- [RFC 1071 – Computing the Internet Checksum](https://www.rfc-editor.org/rfc/rfc1071)
- `man 7 raw`, `man 7 ip`, `man 7 socket`, `man 3 getaddrinfo`
- [GNU inetutils](https://www.gnu.org/software/inetutils/): reference `traceroute` implementation

### AI usage

AI (Claude) was used to review the code for bugs and unhandled edge cases
(reply matching, option validation, error handling), to explain networking
concepts while preparing for the evaluation, and to help write this README.
