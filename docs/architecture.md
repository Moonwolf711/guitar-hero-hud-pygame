# Architecture Specification

## System Overview
This document details the hybrid BLE + 2.4GHz RF architecture for MIDI-triggered synthesizer audio transmission.

## High-Level Design

### Data Flow
```
MIDI Trigger → Synth Engine → Audio Codec → RF TX → Air Interface → RF RX → Audio DAC → Speaker
     ↓                                                                                            ↑
BLE Control Data ────────────────────────────────────────────────────────────────────────────────┘
(Sync, Parameters)
```

### Component Responsibilities

#### Transmitter Side
1. **MIDI Interface**
   - Receive MIDI note-on/note-off events
   - Extract velocity, pitch, timing information
   - Forward to synth engine

2. **Synth Engine**
   - Generate audio waveform based on MIDI input
   - Support multiple waveforms (sine, square, saw, triangle)
   - Envelope shaping (ADSR)

3. **Audio Codec**
   - Compress audio stream for RF transmission
   - Target: 2:1 compression ratio minimum
   - Maintain <5ms codec latency

4. **BLE Stack**
   - Advertise as MIDI device
   - Transmit control parameters
   - Send synchronization timestamps

5. **RF Transmitter**
   - Modulate compressed audio onto 2.4GHz carrier
   - Fixed frequency operation (e.g., 2450 MHz)
   - Packet-based transmission with error detection

#### Receiver Side
1. **RF Receiver**
   - Demodulate 2.4GHz signal
   - Error detection and correction
   - Buffer management for jitter absorption

2. **Audio Decoder**
   - Decompress received audio
   - Reconstruct original waveform
   - Minimize decoding latency

3. **BLE Stack**
   - Receive control data from transmitter
   - Extract synchronization information
   - Adjust playback timing if needed

4. **DAC & Amplifier**
   - Convert digital audio to analog
   - Amplify signal for speaker
   - Filter out quantization noise

## Communication Protocols

### BLE MIDI Profile
- Use Bluetooth LE MIDI Service (0x1827)
- Characteristics:
  - MIDI Input Point (0x2A86)
  - MIDI Output Point (0x2A87)
- Connection interval: 11.25ms minimum
- MTU: 23 bytes minimum, negotiate higher if possible

### RF Audio Protocol
```
Packet Structure:
┌──────────┬─────────┬──────────┬─────────┬──────────┐
│ Preamble │ Sync    │ Header   │ Payload │ CRC      │
│ 8 bits   │ 16 bits │ 16 bits  │ N bits  │ 16 bits  │
└──────────┴─────────┴──────────┴─────────┴──────────┘

Header Fields:
- Packet Type (2 bits): Audio data / Control / Sync
- Sequence Number (6 bits): 0-63 wraparound
- Sample Count (8 bits): Number of audio samples in payload

Payload:
- Compressed audio samples
- Variable length based on compression
```

## Timing Analysis

### End-to-End Latency Budget
| Stage | Estimated Delay | Notes |
|-------|----------------|-------|
| MIDI Processing | 1-2 ms | Interrupt-driven |
| Synth Generation | 1-2 ms | DSP operations |
| Audio Codec | 2-5 ms | Compression algorithm |
| RF Packetization | 1 ms | Buffer fill time |
| RF Transmission | 1-2 ms | Air time + propagation |
| RF Reception | 1 ms | Demodulation |
| Audio Decoding | 2-5 ms | Decompression |
| DAC Conversion | <1 ms | Hardware dependent |
| **Total** | **9-18 ms** | Target: <20 ms |

### Synchronization Strategy
1. Transmitter sends periodic sync packets over BLE
2. Sync packet contains:
   - Current audio sample timestamp
   - MIDI event correlation ID
3. Receiver adjusts playback buffer based on sync
4. Phase-locked loop maintains clock alignment

## Frequency Plan

### BLE Channels
- Advertising: Channels 37, 38, 39
- Data: 37 channels from 2402 MHz to 2480 MHz
- Hop interval: Connection parameter dependent

### RF Audio Channel
**Primary Choice**: 2450 MHz
- Center frequency between BLE channels
- 1 MHz bandwidth
- Outside WiFi channel 1, 6, 11 primary frequencies

**Alternative**: 2488 MHz
- Above BLE range (if module supports)
- Less interference potential
- May have regulatory restrictions

### Interference Mitigation
1. **Frequency Separation**: Maximize distance from BLE hopping frequencies
2. **Time Division**: Mute RF TX during BLE TX/RX (if co-located)
3. **Error Correction**: Add FEC to RF audio packets
4. **Retransmission**: Limited retransmit for critical packets
5. **Adaptive Bitrate**: Reduce quality if interference detected

## Hardware Interfaces

### ESP32 Pin Allocation (Example)
```
Transmitter:
- GPIO 0: nRF24L01+ CE
- GPIO 2: nRF24L01+ CSN
- GPIO 4: I2S Data Out (to external codec if used)
- GPIO 5: I2S Clock
- GPIO 12: I2S Word Select
- GPIO 13: SPI MOSI (nRF24)
- GPIO 14: SPI SCK (nRF24)
- GPIO 15: SPI MISO (nRF24)

Receiver:
- GPIO 0: nRF24L01+ CE
- GPIO 2: nRF24L01+ CSN
- GPIO 4: I2S Data In (from external codec if used)
- GPIO 5: I2S Clock
- GPIO 12: I2S Word Select
- GPIO 13: SPI MOSI (nRF24)
- GPIO 14: SPI SCK (nRF24)
- GPIO 15: SPI MISO (nRF24)
- GPIO 25: DAC Output (internal DAC)
- GPIO 26: DAC Output (internal DAC)
```

### nRF24L01+ Configuration
```cpp
// Recommended settings for audio streaming
- Data Rate: 2 Mbps (maximum)
- RF Power: 0 dBm (maximum for range)
- Channel: 76 (2450 MHz = 2400 + 76*2 - 76 = recalculate)
  Actually: Channel N = (Frequency - 2400) / 1MHz
  For 2450 MHz: Channel = 50
- Auto Acknowledge: Disabled (for streaming)
- Retry Count: 0 (streaming mode)
- Payload Size: 32 bytes (maximum)
```

## Software Architecture

### Firmware Modules

#### Common Libraries
- `ble_midi_handler`: BLE GATT server/client for MIDI
- `rf_driver`: nRF24L01+ low-level driver
- `audio_codec`: Compression/decompression algorithms
- `sync_manager`: Time synchronization logic

#### Transmitter Application
- `main.cpp`: Application entry point
- `synth_engine.cpp`: Waveform generation
- `midi_parser.cpp`: MIDI message processing
- `audio_streamer.cpp`: RF packet preparation

#### Receiver Application
- `main.cpp`: Application entry point
- `audio_renderer.cpp`: DAC output management
- `packet_assembler.cpp`: RF packet reconstruction
- `playback_controller.cpp`: Buffer and timing management

## Testing Strategy

### Unit Tests
- MIDI parsing accuracy
- Codec compression/decompression fidelity
- RF packet encoding/decoding
- BLE characteristic read/write

### Integration Tests
- End-to-end MIDI to audio latency
- Range testing at various power levels
- Interference scenarios (WiFi, Bluetooth devices)
- Multi-device coexistence

### Performance Metrics
- Latency measurement (oscilloscope method)
- Audio quality (THD+N, SNR)
- Packet loss rate vs. distance
- Battery life estimation

## Regulatory Considerations

### FCC Part 15 (USA)
- 2.4 GHz ISM band: Unlicensed operation allowed
- Power limits: +30 dBm EIRP maximum
- nRF24L01+: Compliant at all power settings

### ETSI EN 300 328 (Europe)
- Similar provisions for 2.4 GHz ISM
- Duty cycle restrictions may apply
- Adaptive Frequency Agility recommended

### Certification Path
- Module certification (if using pre-certified modules)
- End-product testing required
- Labeling requirements

## Future Enhancements
1. **Stereo Audio**: Dual RF channels or time-multiplexed
2. **Multiple Receivers**: One-to-many broadcast mode
3. **Bidirectional Control**: Receiver-to-transmitter feedback
4. **Higher Codecs**: Opus integration for better quality
5. **Mesh Networking**: Multi-hop audio distribution

---

*Last Updated: Project Initiation Phase*
*Version: 0.1*
