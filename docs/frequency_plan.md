# Frequency Plan

## Overview
This document details the frequency allocation strategy for coexisting BLE and 2.4GHz RF audio transmission.

## Spectrum Analysis

### 2.4 GHz ISM Band
- **Range**: 2400 MHz to 2500 MHz (100 MHz total)
- **Regulation**: Unlicensed worldwide (with regional variations)
- **Users**: WiFi, Bluetooth, Zigbee, microwave ovens, cordless phones

### BLE Channel Allocation
```
Channel  Frequency (MHz)  Type
─────────────────────────────────
0        2402            Data
1        2404            Data
2        2406            Data
...      ...             ...
36       2478            Data
37       2402            Advertising (Primary)
38       2426            Advertising (Secondary)
39       2480            Advertising (Tertiary)
```

**BLE Data Channels**: 37 channels (0-36)
- Spacing: 2 MHz
- Bandwidth: ~1 MHz per channel (GFSK modulation)
- Total occupied: 2402-2480 MHz (78 MHz)

### WiFi Channel Overlap (2.4 GHz)
```
Channel  Center Freq    Primary Range    Overlaps With
─────────────────────────────────────────────────────────
1        2412 MHz       2401-2423 MHz    BLE 0-5
6        2437 MHz       2426-2448 MHz    BLE 12-18
11       2462 MHz       2451-2473 MHz    BLE 25-31
13       2472 MHz       2461-2483 MHz    BLE 30-36
```

## RF Audio Frequency Selection

### Candidate Frequencies

#### Option 1: 2450 MHz (RECOMMENDED)
- **Position**: Center of ISM band
- **BLE Proximity**: Between channels 23 (2448 MHz) and 24 (2450 MHz)
- **WiFi Proximity**: Between channels 6 and 11
- **Advantages**:
  - Good separation from BLE hopping pattern
  - Not primary WiFi frequency
  - Widely supported by RF modules
  - Regulatory acceptance globally
- **Disadvantages**:
  - Some BLE channels may hop nearby
  - Moderate WiFi interference potential

#### Option 2: 2488 MHz
- **Position**: Above BLE range
- **BLE Proximity**: 8 MHz above highest BLE channel
- **WiFi Proximity**: Above channel 14
- **Advantages**:
  - Maximum separation from BLE
  - No WiFi channel overlap
  - Minimal interference expected
- **Disadvantages**:
  - May exceed nRF24L01+ range (max 2525 MHz)
  - Regional regulatory restrictions
  - Less common frequency

#### Option 3: 2390 MHz
- **Position**: Below BLE range
- **BLE Proximity**: 12 MHz below lowest BLE channel
- **WiFi Proximity**: Below channel 1
- **Advantages**:
  - Maximum separation from BLE
  - No WiFi overlap
- **Disadvantages**:
  - Outside standard 2.4 GHz ISM in some regions
  - May not be supported by all modules
  - Potential regulatory issues

### Selected Frequency: 2450 MHz

**Rationale**:
1. Best balance of availability and interference avoidance
2. Supported by all common 2.4 GHz RF modules
3. Globally acceptable in ISM band
4. Adequate separation from BLE with proper filtering

## nRF24L01+ Channel Calculation

The nRF24L01+ uses the formula:
```
Frequency (MHz) = 2400 + Channel_Number
```

For 2450 MHz:
```
Channel = 2450 - 2400 = 50
```

**Configuration**:
```cpp
#define RF_AUDIO_CHANNEL 50  // 2450 MHz
```

## Interference Analysis

### BLE Hopping Pattern
BLE uses adaptive frequency hopping (AFH):
- Hop interval: Connection parameter (typically 15-50 ms)
- Hop sequence: Pseudo-random across 37 data channels
- AFH removes "bad" channels from hopping sequence

### Potential Interference Scenarios

#### Scenario 1: BLE Channel 23/24 Active
- **BLE Freq**: 2448/2450 MHz
- **RF Audio**: 2450 MHz
- **Separation**: 0-2 MHz
- **Risk**: HIGH
- **Mitigation**: Time-division if co-located

#### Scenario 2: WiFi Channel 6 Active
- **WiFi Freq**: 2437 MHz center, extends to 2448 MHz
- **RF Audio**: 2450 MHz
- **Separation**: 2 MHz edge-to-edge
- **Risk**: MODERATE
- **Mitigation**: Narrow bandwidth filtering

#### Scenario 3: WiFi Channel 11 Active
- **WiFi Freq**: 2462 MHz center, starts at 2451 MHz
- **RF Audio**: 2450 MHz
- **Separation**: 1 MHz edge-to-edge
- **Risk**: MODERATE
- **Mitigation**: Narrow bandwidth filtering

### Interference Probability Matrix

| Interferer | Probability | Impact | Mitigation |
|------------|-------------|--------|------------|
| BLE (own) | 100% | HIGH | Time-division, frequency offset |
| WiFi Ch 6 | MODERATE | MODERATE | Filtering, location |
| WiFi Ch 11 | MODERATE | MODERATE | Filtering, location |
| Other BLE | LOW | LOW | Distance, filtering |
| Microwave | LOW (intermittent) | HIGH | Avoid operation during use |

## Mitigation Strategies

### 1. Frequency Offset Tuning
Fine-tune RF audio frequency to maximize distance from active interferers:
```cpp
// Try slight offsets from 2450 MHz
#define RF_FREQ_OFFSET -1  // 2449 MHz (avoid WiFi Ch 11)
// or
#define RF_FREQ_OFFSET +1  // 2451 MHz (avoid WiFi Ch 6)
```

### 2. Time-Division Multiplexing
If BLE and RF are on same device:
```
Timeline:
[BLE TX] [Guard] [RF TX] [Guard] [BLE RX] [Guard] [RF TX] ...
   1ms     0.1ms   1ms     0.1ms   1ms     0.1ms   1ms
```

Implementation:
- Schedule BLE and RF transmissions alternately
- Use hardware timers for precise timing
- Guard bands prevent overlap

### 3. Spectral Filtering
- Use bandpass filter centered at 2450 MHz
- Bandwidth: 500 kHz - 1 MHz
- Attenuate adjacent frequencies by 20+ dB

### 4. Error Correction
Add forward error correction to RF audio stream:
```
Original:  [Audio Sample N]
Encoded:   [Audio Sample N + Parity Bits]
Decoded:   [Audio Sample N] (even with some bit errors)
```

Recommended: Simple Hamming code or Reed-Solomon

### 5. Adaptive Quality
Monitor packet error rate and adjust:
```cpp
if (packet_error_rate > 5%) {
    reduce_sample_rate();      // Lower bandwidth
    increase_redundancy();     // More error correction
} else if (packet_error_rate < 1%) {
    increase_sample_rate();    // Better quality
    decrease_redundancy();     // More audio data
}
```

## Testing Procedures

### Spectrum Analysis Test
**Equipment**: Spectrum analyzer or SDR (Software Defined Radio)

**Procedure**:
1. Set up transmitter with RF audio streaming
2. Enable BLE connection
3. Observe spectrum around 2450 MHz
4. Identify interference sources
5. Adjust frequency if needed

**Expected Result**: Clear carrier at 2450 MHz with minimal BLE spurs

### Coexistence Test
**Setup**: Both BLE and RF active on same device

**Metrics**:
- BLE throughput with RF active
- RF packet error rate with BLE active
- Compare to baseline (each alone)

**Pass Criteria**: <10% degradation from baseline

### Range Test with Interference
**Procedure**:
1. Measure baseline range (no interference)
2. Add WiFi router at 2437 MHz (Ch 6)
3. Add WiFi router at 2462 MHz (Ch 11)
4. Enable BLE hopping
5. Measure range in each scenario

**Documentation**: Record distance vs. packet loss rate

## Alternative Approaches

### Spread Spectrum for RF Audio
Instead of fixed frequency, use slow frequency hopping:
- Hop between 3-5 frequencies around 2450 MHz
- Synchronize hops between TX and RX
- Avoid frequencies with detected interference

**Benefits**: Better interference immunity
**Costs**: Increased complexity, synchronization overhead

### Dual-Band Approach
Use different frequency bands entirely:
- BLE: 2.4 GHz (required)
- RF Audio: 915 MHz (US) or 868 MHz (EU)

**Benefits**: No interference possible
**Costs**: Different hardware, regulatory complexity

## Regulatory Compliance

### FCC Part 15.247 (USA)
- Allows intentional radiators in 2.4-2.4835 GHz
- Power limit: +30 dBm (1 Watt) EIRP
- nRF24L01+ compliant at all settings

### ETSI EN 300 328 (Europe)
- Similar frequency range
- Power limit: +20 dBm (100 mW) typical
- Duty cycle restrictions for some modes

### Recommendation
- Keep RF power at +0 dBm or less for most applications
- This ensures compliance and reduces interference to others
- Increase power only if range requirements demand it

## Summary

**Selected Configuration**:
- RF Audio Frequency: **2450 MHz** (Channel 50 on nRF24L01+)
- Bandwidth: **1 MHz** (adjustable based on audio requirements)
- BLE: Standard adaptive hopping across 37 channels
- Mitigation: Time-division (if co-located) + error correction

**Next Steps**:
1. Implement basic RF link at 2450 MHz
2. Test with BLE active
3. Measure interference impact
4. Fine-tune frequency if needed
5. Document optimal settings for production

---

*Version: 0.1*
*Last Updated: Project Initiation*
