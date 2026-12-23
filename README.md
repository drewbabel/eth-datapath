# eth-datapath

[![CI](https://github.com/drewbabel/eth-datapath/actions/workflows/ci.yml/badge.svg)](https://github.com/drewbabel/eth-datapath/actions/workflows/ci.yml)

A 2-port cut-through gigabit Ethernet switching datapath in SystemVerilog on a Digilent Nexys Video FPGA, with:

- A destination-address classifier that reaches a verdict on a frame's first 6 bytes.
- Virtual output queues of 2048 bytes per destination on each ingress port that admit only whole frames.
- A request-grant-accept scheduler with round-robin arbiters and a skid stage on each output.
- A credit-based link from switch egress to transmit, proved never to let the sender outrun the receiver.
- A 2048-byte elastic buffer on each ingress port, with overflow and drop counters the host can read.
- A 32-bit free-running counter stamping each frame's first bit in and last bit out, reporting minimum, maximum, sum, and count.
- A line-rate frame generator inside the design, which keeps the host out of the traffic path during a measurement.
- A 32-register control plane reached over a UART to AXI4-Lite bridge.

![Datapath block diagram](docs/datapath_block.svg)

## Performance

### Latency

| Frame (bytes) | Host minimum (µs) | Host mean (µs) | Host maximum (µs) | Generator (µs) |
|---------------|-------------------|----------------|-------------------|----------------|
| 64 | 0.896 | 0.900 | 0.904 | 0.744 |
| 128 | 1.408 | 1.412 | 1.416 | 1.256 |
| 256 | 2.432 | 2.436 | 2.440 | 2.280 |
| 512 | 4.480 | 4.484 | 4.488 | 4.328 |
| 1024 | 8.576 | 8.580 | 8.584 | 8.424 |
| 1518 | 12.528 | 12.532 | 12.536 | 12.376 |

Cut-through latency from first bit in to first bit out is 320 to 328 ns with a mean of 324 ns. The measurement does not include the board's PHY because the probe stamps the Ethernet controller's GMII signals. Every frame enters and leaves port 0.

RFC 8238 requires times from first bit in to last bit out. Each time in the table therefore includes the frame's own time on the wire. A host sent 34,005 to 100,000 timed frames at each size. Generated frames enter after the controller's receive path and take a fixed 21 cycles at 3 offered rates up to line rate.

### Throughput

| Frame (bytes) | Frames/s | Percent of line rate | Frame without FCS (Mb/s) |
|---------------|----------|----------------------|--------------------------|
| 64 | 1,488,095 | 100.0 | 714.3 |
| 128 | 844,595 | 100.0 | 837.8 |
| 256 | 452,899 | 100.0 | 913.0 |
| 512 | 234,962 | 100.0 | 954.9 |
| 1024 | 119,732 | 100.0 | 977.0 |
| 1518 | 81,274 | 100.0 | 984.4 |

RFC 2544 defines throughput as the highest offered rate a device forwards with zero loss. Every row comes from a binary search on the generator's idle gap between frames, settling on a gap that forwarded 100,000 of 100,000.

## Verification

| Method | Scope |
|--------|-------|
| SymbiYosys proofs | `axil_csr` readback at 3 width settings, `axis_skid` payload held across a stall, `axis_switch` one source per output with a frame never interleaved, `rr_arbiter` and `axis_switch` bounded wait, `classifier` at 2 table sizes, `voq` no write to a full queue at 2 queue counts, `voq` + `axis_switch` data offered only from the paired queue, `credit_sender` + `credit_fifo` credit conservation |
| Self-checking testbenches | Every module, plus a `datapath_top` test driving the control plane over the bridge |
| Nexys Video | Both tables above, over a live link |

 An inductive proof of credit conservation bounds bytes in flight by free buffer space and makes the link lossless. Note: The vendored Ethernet controller carries no proof.

## Implementation

Post-route utilization per module from AMD Vivado 2026.1 on the Xilinx Artix-7 XC7A200T, reproducible with `vivado/impl_nexys_video.tcl`. A module instantiated on both ports shows the sum of its 2 instances. `tx_shim` merges into the datapath during optimization and has no row of its own.

| Module | Logic LUTs | LUTRAM | Flip-flops | Block RAMs (18 Kb each) |
|--------|------------|--------|------------|-------------------------|
| `credit_sender` | 16 | 0 | 10 | 0 |
| `credit_fifo` | 22 | 8 | 32 | 0 |
| `axis_switch` | 33 | 0 | 36 | 0 |
| `uart_axil` | 121 | 0 | 114 | 0 |
| `frame_gen` | 156 | 0 | 137 | 0 |
| `axil_csr` | 174 | 0 | 549 | 0 |
| `voq` | 182 | 0 | 276 | 8 |
| `latency_probe` | 197 | 24 | 512 | 0 |
| `eth_mac_1g_rgmii_fifo` | 291 | 28 | 384 | 0 |
| `rx_shim` | 532 | 24 | 448 | 4 |
| `board_top` (total) | 1715 | 84 | 2500 | 12 |

The Ethernet controller and its asynchronous stream queues come from Alex Forencich's `verilog-ethernet`, vendored under `lib/`. Port 1 is built without a controller because the board has 1 Ethernet connector.

### Timing

One `MMCME2_BASE` generates 125 MHz for the logic and the transmit clock, a 90-degree copy of that clock for the RGMII output, and 200 MHz for the input delay reference. The routed design meets every constraint in AMD Vivado 2026.1, with 0.633 ns of worst setup slack and 0.056 ns of worst hold slack.

## Building and running

```
make MOD=axis_switch                                        # run a module's testbench
make wave MOD=axis_switch                                   # run it and open the waveform in Surfer
make formal MOD=credit_link                                 # run a module's SymbiYosys proofs
make trace MOD=credit_link                                  # print a formal counterexample as text
make elaborate                                              # check the board top resolves
vivado -mode batch -source vivado/impl_nexys_video.tcl      # build the bitstream
openFPGALoader -b nexysVideo vivado/build/nv/board_top.bit  # flash the bitstream
python3 host/measure.py --iface IFACE --sweep               # measure latency with frames from a host
python3 host/measure.py --hwgen --sweep --gap 24            # measure latency with generated frames at line rate
python3 host/measure.py --rfc2544 --sweep                   # search for the lossless rate
```
