# Build targets and offline capture notes

This is an offline PCAP-processing demonstration. It reads saved packets and writes a new PCAP; it does not capture a live interface or block active network connections.

## Choose the right build target

The root `CMakeLists.txt` currently builds `packet_analyzer` from `src/main.cpp`, `src/pcap_reader.cpp`, and `src/packet_parser.cpp`. That is not the same executable as the multi-threaded `dpi_engine` described in the main README.

To build the multi-threaded implementation on Linux, macOS, or WSL with a C++17 compiler, run the following from the repository root. The `build/` directory keeps the executable separate from checked-in files.

```bash
mkdir -p build
g++ -std=c++17 -pthread -O2 -I include -o build/dpi_engine \
    src/dpi_mt.cpp src/pcap_reader.cpp src/packet_parser.cpp \
    src/sni_extractor.cpp src/types.cpp
```

For the single-threaded implementation, use `src/main_working.cpp` instead of `src/dpi_mt.cpp` and choose a different executable name. See [README.md](README.md#10-building-and-running) and [WINDOWS_SETUP.md](WINDOWS_SETUP.md) for the existing platform-specific commands.

## Try the synthetic capture without changing tracked files

The included `test_dpi.pcap` is a demonstration input. `generate_test_pcap.py` writes a file named `test_dpi.pcap` in its current working directory. Generate a fresh sample under `build/` instead of overwriting the checked-in capture:

```bash
(cd build && python3 ../generate_test_pcap.py)
./build/dpi_engine build/test_dpi.pcap build/unfiltered.pcap
./build/dpi_engine build/test_dpi.pcap build/filtered.pcap --block-app YouTube
```

Expected checks (not a recorded test run): both commands should produce separate PCAP outputs and a processing report. The filtered output should omit matching packets identified by the blocking rule. The multithreaded output need not preserve the exact packet order, so compare report counts and capture contents rather than byte-for-byte ordering.

## Scope and limitations

- The parser focuses on Ethernet and IPv4 transport headers. It is not a general-purpose protocol decoder.
- The main DPI paths inspect individual packet payloads for TLS ClientHello/SNI on port 443 and HTTP Host on port 80. They do not decrypt TLS application data or reconstruct arbitrary TCP streams. Encrypted ClientHello or a handshake split across packets can prevent hostname classification.
- Application labels are heuristic, not definitive proof of a service or a user's activity. Domain rules use substring matching; they are not exact DNS-name policies.
- Only inspect captures you own or are authorized to examine. Real PCAP files can contain sensitive data; use the synthetic sample when sharing a demo.
