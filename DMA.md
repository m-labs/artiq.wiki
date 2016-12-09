# ARTIQ Direct Memory Access (DMA) [#553](../issues/553)

DRTIO is a time and data transfer system that allows ARTIQ RTIO channels to be distributed among several satellite devices synchronized and controlled by a central master device.

The link is a high speed duplex serial line operating at 1Gbps or more, over copper or optical fiber. Time transfer and clock recovery may be done over the serial link alone, or assisted by auxiliary signals. The DRTIO system shall be organized as much as possible to support porting to different types of transceivers (Xilinx MGTs, Altera MGTs, soft transceivers running off regular FPGA IOs, etc.) and different synchronization mechanisms.

The main source of DRTIO traffic is the remote control of RTIO output and input channels. The protocol shall be optimized to maximize throughput and minimize latency, and shall handle flow control and error conditions (underflows, overflows, etc.)

The DRTIO protocol shall also support auxiliary, low-priority and non-realtime traffic. The auxiliary channel shall support overriding and monitoring TTL I/Os. Auxiliary traffic shall never interrupt or delay the main traffic, so that it cannot cause unexpected poor performance (e.g. RTIO underflows).

Optionally, DRTIO switches may be supported, allowing the devices to be arranged in a tree configuration.

The lower layers of DRTIO are similar to White Rabbit, with the following main differences:
- lower latency
- deterministic latency
- real-time/auxiliary channels
- higher bandwidth
- guaranteed cut-through switching
- automatic enumeration
- no Ethernet compatibility
- only star or tree topologies are supported

From ARTIQ kernels, DRTIO channels are used in the same way as local RTIO channels.
 - https://github.com/m-labs/drtio_transceiver_test
 - https://github.com/m-labs/artiq_drtio


## API sketch

```python
# obtain a handle to a named DMA sequence
my_burst = DMA("my_burst")
# record events into it
with my_burst:
    delay(10*ns)
    ttl0.pulse(20*ns)
    for i in range(100):
        dds2.pulse(300*MHz + i*1*MHz, 220*ns)
# timeline is unaltered and rewound to before the `with`

# potentially in a new experiment, new kernel:

# retrieve a reference to a previously recorded DMA sequence
my_pulse = DMA("my_burst")
t = now_mu()
for i in range(100)
    ttl2.pulse(3*us)
    # trigger one playback of the sequence on one engine
    my_pulse.play()
    # timeline advanced by length of my_pulse
assert t + seconds_to_mu(100*(3*us + 250*ns)) == now_mu()

# wait until the DMA engine has finished
my_pulse.wait()

# release the DMA sequence
my_pulse.free()
```

## Features

* DMA sequences persist across kernels/experiments. Otherwise the traffic and CPU time for recording would reduce the benefit.
* There are two use cases: generating the RTIO event sequences at compile time or at runtime. Runtime seems more powerful and generic, especially if sequences persist.
* `DMA().play()` should not be blocking.
* There should be a `DMA().wait()` method to wait for DMA completion.
* Re-recording an in-use output DMA sequence is forbidden.
* DMA should be able to saturate a few FIFOs and the PHYs. That is one event per two coarse RTIO cycle for a few channels in parallel: 62.5 MHz for a few channels. With 128 bit event data at 62.5 MHz 64 Gbit/s DRAM bandwidth could be sufficient to saturate 8 channels.
* Large DMA sequences are mostly stalled by FIFO depth and won't be limited by DMA. In other cases they will compete for memory bandwidth and slow down the CPU.


## Format

* An event in a DMA sequence should be serialized as `[length, channel_number, timestamp, data]`. A DMA sequence is a concatenation of events.
* Timestamps in a DMA sequence are relative to the beginning of the sequence, but purely additive: no scaling of timestamps.
* Timestamp encoding should be the same as for DRTIO. If DRTIO supports compressed timestamps (relative timestamps of reduced width) DMA should support the same.
* The first timestamp is whatever delay the first event has w.r.t. to the logical start of the sequence.
* RTIO events in DMA are variable length with up to 512 bit data.
* DMA sequences can be stored sequentially in DRAM. Old sequences are marked as unused explicitly by the experiment (`DMA().free()`). When the pointer the free DMA memory (wrapping) reaches an in-use DMA sequences, that's an OutOfMemory exception. Leaking DMA sequences is the user's fault.


## Multiple engines

* There should be multiple (4?) DMA engines. Otherwise only one DMA sequence can be replayed at any given time. 
* With multiple engines DMA sequences can be "composed" and would interleave automatically through arbitration at the RTIO interface.
* It might be good to support DMA sequences triggering replay of other DMA sequences (separate/same engine(s)?).


## Arbitration

* There needs to be arbitration between the kernel accessing RTIO channels and the DMA engine doing the same.
* That arbiter should be round-robin.
* The arbitration does not need to be granular. The claim can be on the "entire" RTIO API.
* The memory arbiter is round-robin. There will be a slow-down due to sharing of the bandwidth and DRAM dynamics but no (inherent) starvation. The slow-down seems irrelevant since the DRAM can easily outpace the CPU.
* If multiple engines or the kernel and a DMA engine, or DDMA and DRTIO upstream access the same channel, they risk generating out-of-sequence events.
* This design will also need to foresee distributed DMA. Then concurrency becomes yet a bit trickier. The arbitration would be at the remote end and would need to handle the FIFO status traffic and "FIFO full" events.

## DMA for input events

* It seems that DMA segments can be restricted to either input-only or output-only.
* Input DMA segments need to know which channels to collect.
* Input DMA segments have pre-allocated memory. Their max length is specified at creation time.
* They poll the channels round-robin. Polling rate should be maximized but it seems ok to poll one channel per cycle. This reduces the maximum event rate for a single channel in a larger collection group. Users can allocate/split channels to multiple engines/simultaneous DMA sequences.
* Input and output DMA share the same arena.

## Distributed DMA (DDMA)

* DMA data should be distributed: the DRTIO links are slower than local fabric and DRAM bandwidth.
* The (DRTIO) gateware should determine where to intercept DRTIO events in DMA record mode and which DMA sequence to record into.
* The gateware should trigger (broadcast) the execution of a DMA sequence.
* Output DDMA for remote channels should be supported (i.e. the DMA engine on Metlino and the channel on Kasli).
* Input DDMA for remote channels should not be supported. The polling traffic would kill the advantage.

## TODO

* Input DMA API
* Interaction with the analyzer (record only `play()` or do full distributed recording)