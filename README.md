### This project demonstrates my ability to independently learn a complex technical topic, implement it in Python, build a reproducible Docker environment, test the implementation and document the results.

### Dieses Projekt demonstriert meine Fähigkeit, ein komplexes technisches Thema selbstständig zu erlernen, es in Python umzusetzen, eine reproduzierbare Docker-Umgebung aufzubauen, die Implementierung zu testen und die Ergebnisse zu dokumentieren.

# BGPsec with Falcon-512: A Working Post-Quantum Implementation

This repository contains a working Python implementation of a BGPsec-style path signature chain, using Falcon-512 signatures from liboqs. It shows that 15-hop paths with Falcon-512 are technically feasible: the UPDATE lands around 10 KB, and signing and verification stay well under a millisecond per hop.

## What This Proves

There's been a lot of discussion about whether post-quantum cryptography can work for BGP security. People have claimed that signature sizes would be too large, that performance would be too slow, or that the messages wouldn't fit in network infrastructure. This implementation is my evidence on the size and speed questions.

I have created and verified 15-hop and 80-hop paths with Falcon-512 signatures. On the 15-hop path the BGP UPDATE is about 10 KB (9.8 KB, 9992 bytes in `examples/validation_results.json`). That is past a maximum jumbo frame (9216 bytes), so the message needs TCP segmentation, and it sits in the 8–15 KB range of observed BGP UPDATE sizes. Signing takes about 0.3 ms per hop and verification about 0.1 ms per hop. Those are approximate: `test_15hop.py` and `test_80hop.py` print the numbers for the machine you run them on, and Falcon-512 signatures vary a little in length (about 650–690 bytes). In these tests every signature verified.

This shows that a Falcon-512 signature chain at these path lengths is fast enough to be worth measuring. Deployment is a different problem.

The takeaway: the work here is the technical feasibility of the sizes and the signature cost. Rolling this out would still depend on coordination, economics, and policy. What I can show is that the cryptography and this path-signing code work.

## Technical Results

### Hop Analysis

[Scaling Analysis Results](results/scaling_analysis_results.md)

That write-up is one recorded run of `test_scaling.py` (1–15 hops). Message size scales linearly and matches the 15-hop test (about 9.8 KB at 15 hops). The millisecond figures move with the CPU.

### 15-Hop Realistic Test

This is a long path. Typical Internet paths are 3–8 hops.

![15-hop test log](results/15hop_log.png)

The message is larger than a maximum jumbo frame (9216 bytes) and inside the observed 8–15 KB range for BGP UPDATEs. TCP segmentation covers the overflow on current networks.

### 80-Hop Extreme Stress Test

This stress test pushes the same code far past any realistic AS path.

![80-hop test log](results/80hop_log.png)

At 80 hops the UPDATE is about 52 KB. Signing and verification still succeed, and the attribute stays under BGP's 65535-byte limit for a single path attribute. Real paths are usually 3–8 hops, so this is a stress test.

## Project Structure

```
bgpsec-falcon512/
├── README.md                        # This file
├── LICENSE                          # MIT
├── requirements.txt                 # Python dependencies (liboqs-python)
├── demo.py                          # Interactive demonstration
├── test_15hop.py                    # 15-hop path test
├── test_80hop.py                    # 80-hop stress test
├── test_scaling.py                  # 1–15 hop size and timing sweep
├── modules/
│   ├── __init__.py                  # Package exports
│   ├── bgpsec.py                    # Attribute encoding and Falcon-512 sign/verify
│   ├── bgp_message.py               # BGP UPDATE encoding
│   └── path_signature.py            # Path signature generation and verification
├── results/
│   ├── scaling_analysis_results.md  # Recorded scaling write-up
│   ├── 15hop_log.png                # 15-hop test log
│   └── 80hop_log.png                # 80-hop test log
├── examples/                        # Test output (JSON is checked in; *.bin is gitignored)
│   ├── validation_results.json      # Latest 15-hop results
│   ├── 80hop_validation_results.json
│   └── scaling_analysis.json
├── Dockerfile                       # Image that builds liboqs from source
├── Dockerfile.alternative           # Unused experiment: Debian liboqs-dev, no entrypoint
├── docker-compose.yml               # Service name: bgpsec
├── docker-entrypoint.sh             # Checks liboqs, then runs the given command
└── .dockerignore
```

`test_15hop.py` also writes `examples/15hop_update.bin`. `test_80hop.py` writes `examples/80hop_update.bin`. Both binaries are gitignored.

## Getting Started

### Prerequisites

- Python 3.10 or higher
- Docker and Docker Compose (the practical way to run this on Windows)

### Docker Setup (Recommended)

Docker is the easy path, especially on Windows. The image builds liboqs from source, installs the packages in `requirements.txt`, and `docker-entrypoint.sh` checks that `/usr/local/lib/liboqs.so` loads before it runs your command. The Compose service is named `bgpsec`.

Build with Compose:

```bash
docker compose build
```

Or build the image directly from the Dockerfile:

```bash
docker build -t bgpsec-falcon512 .
```

15-hop test:

```bash
docker compose run --rm bgpsec python test_15hop.py
```

80-hop stress test:

```bash
docker compose run --rm bgpsec python test_80hop.py
```

Interactive demo (it prompts for an AS path and a prefix, so it needs a TTY):

```bash
docker compose run --rm -it bgpsec python demo.py
```

The same three commands without Compose, after the `docker build` above:

```bash
docker run --rm bgpsec-falcon512 python test_15hop.py
docker run --rm bgpsec-falcon512 python test_80hop.py
docker run --rm -it bgpsec-falcon512 python demo.py
```

`docker compose run` bind-mounts this directory at `/app`, so it executes the files you have checked out. `docker run` uses the copy baked into the image. If you start the container with no command, the entrypoint opens a shell. `docker-compose` (hyphenated) is the same tool if that is the binary installed on your machine. I developed this and ran the tests through Docker.

### Native Installation

To run it directly you need liboqs and liboqs-python. On Linux:

```bash
# Install system dependencies
sudo apt-get update
sudo apt-get install build-essential python3-dev git cmake ninja-build libssl-dev

# Install Python dependencies
pip install -r requirements.txt
```

`liboqs-python` builds liboqs itself when it cannot find the shared library. That build needs the compiler, cmake, ninja, and OpenSSL headers from the `apt-get` line above.

On Windows, building liboqs is painful. Docker is strongly recommended there. I have only built and run this in Docker.

Once the dependencies are installed:

```bash
# Realistic 15-hop test
python test_15hop.py

# Extreme 80-hop stress test
python test_80hop.py

# Interactive demo (press Enter at both prompts to take the defaults)
python demo.py
```

## Reproducibility

The tests are reproducible in the ways that matter for this repo. `test_15hop.py` uses the AS path in `create_15hop_test_path()` (real operator AS numbers such as Google, Level 3, Telia, NTT, and Cogent, plus documentation AS numbers from 64512 upward) and the prefix 192.0.2.0/24.

To reproduce that run:

1. Use the AS path in `create_15hop_test_path()` in `test_15hop.py`
2. Use the NLRI prefix 192.0.2.0/24
3. Run the test and compare the output

Keypairs are generated fresh each run, so the signature bytes change. Falcon-512 signatures vary slightly in length (about 650–690 bytes). Message size, the pass/fail result, and the per-hop timing shape stay consistent. Expect the 15-hop UPDATE to stay around 10 KB.

The tests write:

- `examples/15hop_update.bin`: the BGP UPDATE bytes
- `examples/validation_results.json`: sizes, timings, and verification status
- `examples/80hop_update.bin` and `examples/80hop_validation_results.json` from the 80-hop test

## Implementation Details

### BGPsec Suite ID

I used suite ID 0x03 for Falcon-512. That value is a placeholder for this proof of concept. IANA has not assigned a Falcon-512 suite ID for BGPsec.

### Path Signature Algorithm

The design follows the BGPsec idea in RFC 8205: each AS adds a signature over the path accumulated so far, and a receiver checks that chain. The bytes on the wire are a simplified layout I wrote for these tests, so a BGP speaker that implements RFC 8205 will not parse them as BGPsec.

In this code, hop i signs:

```
Data_To_Sign = Secure_Path (segments through hop i) | Signature_Blocks (signatures before hop i) | NLRI
Signature = Sign(SK_i, Data_To_Sign)
```

Where:

- SK_i is the Falcon-512 private key of AS i, held inside that hop's liboqs signer
- Secure_Path is the list of segments up through this hop, each encoded as AS number (4 bytes), pCount (1 byte), flags (1 byte)
- Signature_Blocks are the earlier signatures, each encoded as suite ID (1 byte), signature length (2 bytes), signature
- NLRI is the encoded prefix (192.0.2.0/24 is 4 bytes)

RFC 8205 signs a different octet string (target AS, algorithm suite, flags, and a hash of the covered data). Its Secure_Path carries a 2-octet length and segments ordered pCount, Flags, AS number. Each signature segment includes a 20-byte Subject Key Identifier. The standard attribute is optional and non-transitive, with the IANA BGPsec path attribute type code. This code sets the optional and transitive flags, uses type code 17, and does not emit an SKI. pCount is always 1 here.

Each hop extends the bytes signed by the previous hop, which is the chain the tests verify.

### BGP UPDATE Encoding

`BGPUpdateMessage` writes a BGP header as in RFC 4271: 16-byte marker of 0xFF, total length, type 2 (UPDATE). The body then contains the total path-attribute length, the attributes, and the NLRI. The 2-octet Withdrawn Routes Length that RFC 4271 places at the start of the UPDATE body is omitted. That is sufficient for the tests. It is a partial UPDATE encoding.

### Cryptographic Library

Signatures come from liboqs through the liboqs-python bindings. Falcon-512 is liboqs's implementation of the algorithm.

## Validation

The test scripts check what this code actually does:

- Path signature generation: one Falcon-512 signature per hop
- Path signature verification: each signature checked with that hop's public key
- UPDATE encoding: the simplified layout described above
- Size and timing: printed per run, and saved under `examples/`

`test_15hop.py`, `test_80hop.py`, and `demo.py` all report per-hop verification. They do not test interoperability with an RFC 8205 implementation.

## Citation

If you use this code or reference this work, please cite:

```bibtex
@software{bgpsec_falcon512_2025,
  author = {Moes, Sam},
  title = {BGPsec Implementation with Falcon-512 Post-Quantum Signatures},
  year = {2025},
  month = {December},
  url = {https://github.com/daemon-tech/bgpsec-falcon512},
}
```

## License

MIT License. See LICENSE file for details.

## Acknowledgments

This implementation builds on:

- liboqs (https://github.com/open-quantum-safe/liboqs) — the Open Quantum Safe cryptography library
- RFC 8205 — BGPsec Protocol Specification
- RFC 4271 — A Border Gateway Protocol 4 (BGP-4)

## Author

Sam Moes  
December 2025
