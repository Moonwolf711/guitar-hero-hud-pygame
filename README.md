# 2.4 GHz BLE + RF Audio Project

## Project Overview
Hybrid system using BLE for MIDI trigger events and control data, combined with proprietary 2.4 GHz RF for high-speed, low-latency audio transmission from a MIDI-triggered synthesizer to a dedicated speaker.

## Why This Architecture?
- **BLE Limitations**: Standard BLE cannot handle high-quality real-time audio streaming efficiently
- **Solution**: Use BLE for what it's good at (control data, MIDI) and dedicated RF for audio
- **Benefits**: Lower latency, better audio quality, more control over transmission parameters

## System Architecture

### Transmitter Device (Synthesizer Side)
```
┌─────────────────────────────────────┐
│  MIDI Input → Synth Engine          │
│         ↓                           │
│  Audio Codec (Compression)          │
│         ↓                           │
│  ┌──────────────┐  ┌─────────────┐  │
│  │ BLE Module   │  │ 2.4GHz RF   │  │
│  │ (MIDI Data)  │  │ (Audio)     │  │
│  └──────────────┘  └─────────────┘  │
│         ↓                   ↓       │
│    Antenna 1           Antenna 2    │
└─────────────────────────────────────┘
```

### Receiver Device (Speaker Side)
```
┌─────────────────────────────────────┐
│  ┌──────────────┐  ┌─────────────┐  │
│  │ BLE Module   │  │ 2.4GHz RF   │  │
│  │ (Sync/Data)  │  │ (Audio)     │  │
│  └──────────────┘  └─────────────┘  │
│         ↓                   ↓       │
│  Sync Logic        Audio Decoder    │
│         ↓                   ↓       │
│         └─────────┬─────────────────┘
│                   ↓                 │
│            DAC + Amplifier          │
│                   ↓                 │
│               Speaker               │
└─────────────────────────────────────┘
```

## Hardware Recommendations

### Microcontroller Options
| Platform | Pros | Cons | Best For |
|----------|------|------|----------|
| **ESP32** | Dual-core, WiFi+BT built-in, affordable | Higher power consumption | Prototyping, development |
| **nRF52840** | Excellent BLE, low power, ARM Cortex-M4 | No WiFi, needs external RF | Production, battery-powered |
| **STM32 + External** | Full control, flexible | More complex design | Custom requirements |

### RF Transceiver Modules
| Module | Max Data Rate | Frequency Range | Notes |
|--------|--------------|-----------------|-------|
| **nRF24L01+** | 2 Mbps | 2.4-2.525 GHz | Inexpensive, widely available |
| **CC2500** | 500 kbps | 2.4-2.4835 GHz | TI, configurable |
| **Si446x** | Up to 1 Mbps | 119-930 MHz (some 2.4GHz variants) | Silicon Labs, flexible |
| **APC220** | 19.2 kbps | 418-438 MHz | Not 2.4GHz but alternative |

**Recommended**: nRF24L01+ for prototyping due to cost and availability

### BLE Modules
- **Built-in**: ESP32, nRF52 series
- **External**: HM-10, Bluefruit Feather, Adafruit BLE modules

## Frequency Planning

### BLE Operation
- **Band**: 2.4 GHz ISM (2402-2480 MHz)
- **Channels**: 40 channels (3 advertising, 37 data)
- **Spacing**: 2 MHz
- **Method**: Adaptive Frequency Hopping (AFH)

### RF Audio Channel Selection
To minimize interference with BLE:
1. **Option A**: Use frequency outside BLE hopping range
   - Recommended: 2488-2500 MHz (if module supports)
   
2. **Option B**: Use fixed channel between BLE hops
   - Monitor BLE hopping pattern
   - Select least-used frequency
   
3. **Option C**: Time-division multiplexing
   - Coordinate BLE and RF transmission timing

**Initial Recommendation**: 2450 MHz center frequency with 1 MHz bandwidth

## Audio Specifications

### Target Performance
- **Latency**: <20 ms end-to-end (musical performance requirement)
- **Sample Rate**: 44.1 kHz or 48 kHz
- **Bit Depth**: 16-bit minimum
- **Compression**: Required to fit RF bandwidth

### Codec Options
| Codec | Bitrate | Latency | Complexity |
|-------|---------|---------|------------|
| **PCM (uncompressed)** | 705.6 kbps (44.1kHz/16bit stereo) | Minimal | Low |
| **ADPCM** | ~350 kbps | Low | Low |
| **Opus** | 64-128 kbps | 5-20 ms | Medium |
| **Custom PCM reduction** | 256-512 kbps | Minimal | Low |

**Recommendation**: Start with ADPCM or reduced-sample-rate PCM for simplicity

## Project Directory Structure
```
/workspace/
├── README.md                    # This file
├── docs/
│   ├── architecture.md          # Detailed system design
│   ├── frequency_plan.md        # RF frequency allocation
│   ├── protocol_spec.md         # Communication protocols
│   └── hardware_selection.md    # Component choices
├── hardware/
│   ├── transmitter/
│   │   ├── schematic/           # Circuit diagrams
│   │   ├── pcb/                 # PCB design files
│   │   └── bom/                 # Bill of materials
│   └── receiver/
│       ├── schematic/
│       ├── pcb/
│       └── bom/
├── firmware/
│   ├── transmitter/
│   │   ├── src/
│   │   │   ├── main.cpp         # Main application
│   │   │   ├── ble_midi.cpp     # BLE MIDI handling
│   │   │   ├── rf_audio_tx.cpp  # RF audio transmission
│   │   │   └── audio_codec.cpp  # Audio compression
│   │   ├── include/
│   │   └── platformio.ini       # PlatformIO config
│   └── receiver/
│       ├── src/
│       │   ├── main.cpp
│       │   ├── ble_sync.cpp     # BLE synchronization
│       │   ├── rf_audio_rx.cpp  # RF audio reception
│       │   └── audio_dac.cpp    # DAC output
│       ├── include/
│       └── platformio.ini
├── simulations/
│   ├── frequency_analysis/      # Interference modeling
│   └── latency_testing/         # Performance simulation
└── tests/
    ├── unit/                    # Unit tests
    ├── integration/             # Integration tests
    └── performance/             # Latency & quality tests
```

## Development Phases

### Phase 1: Proof of Concept
- [ ] Set up basic BLE communication between two devices
- [ ] Implement simple MIDI message transmission
- [ ] Test nRF24L01+ basic data transmission
- [ ] Measure baseline latency

### Phase 2: Audio Pipeline
- [ ] Implement audio capture on transmitter
- [ ] Develop audio codec/compression
- [ ] Stream audio over RF link
- [ ] Implement audio playback on receiver

### Phase 3: Integration
- [ ] Synchronize BLE control data with RF audio
- [ ] Optimize frequency planning to reduce interference
- [ ] Implement error correction for RF audio
- [ ] End-to-end latency optimization

### Phase 4: Optimization
- [ ] Audio quality improvements
- [ ] Power consumption optimization
- [ ] Range testing and antenna optimization
- [ ] Multi-device support (optional)

## Key Technical Challenges

### 1. Interference Management
**Problem**: BLE frequency hopping may interfere with fixed RF audio frequency

**Solutions**:
- Careful frequency selection
- Time-division approach
- Spread spectrum techniques for RF audio
- Error correction coding

### 2. Latency Requirements
**Target**: <20 ms for musical applications

**Contributors**:
- Audio codec delay: 2-5 ms
- RF transmission: 1-2 ms
- Processing overhead: 5-10 ms
- Buffer management: 5-10 ms

### 3. Synchronization
**Challenge**: Keeping MIDI triggers aligned with audio output

**Approach**:
- Timestamp MIDI events over BLE
- Include sync packets in RF audio stream
- Phase-locked loop for clock recovery

### 4. Audio Quality vs. Bandwidth
**Trade-off**: Higher quality requires more bandwidth

**Strategy**:
- Start with mono audio at 22.05 kHz / 16-bit
- Use ADPCM compression (2:1 ratio)
- Target ~350 kbps RF data rate
- nRF24L01+ @ 2 Mbps provides headroom

## Getting Started

### Prerequisites
- PlatformIO or Arduino IDE
- Two development boards (ESP32 recommended for start)
- Two nRF24L01+ modules
- Basic electronics components
- Audio input/output hardware

### Initial Setup Commands
```bash
# Create project structure
mkdir -p docs hardware/{transmitter,receiver} firmware/{transmitter,receiver}
mkdir -p simulations/{frequency_analysis,latency_testing}
mkdir -p tests/{unit,integration,performance}

# Initialize firmware projects (using PlatformIO)
cd firmware/transmitter
pio init --board esp32dev

cd ../receiver
pio init --board esp32dev
```

## Next Steps
1. **Confirm hardware platform** (recommend starting with ESP32 + nRF24L01+)
2. **Order development hardware** if not already available
3. **Set up development environment** (PlatformIO, drivers, etc.)
4. **Begin Phase 1** with basic BLE and RF communication tests

## Resources
- Bluetooth SIG MIDI Profile Specification
- nRF24L01+ Datasheet
- ESP32 Technical Reference Manual
- Opus Audio Codec Documentation
- IEEE 802.15.4 Standard (for RF concepts)

---

*This project combines wireless control and audio transmission for musical applications. The hybrid approach leverages BLE's strengths for control while using dedicated RF for low-latency audio.*
