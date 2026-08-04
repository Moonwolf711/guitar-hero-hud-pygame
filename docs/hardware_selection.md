# Hardware Selection Guide

## Overview
This document provides detailed hardware recommendations for the BLE + RF audio transmission project, with focus on cost-effective prototyping and production-ready options.

## Recommended Development Kit (Starter)

### Complete BOM for Prototyping
**Quantity: 2 sets** (1 transmitter, 1 receiver)

| Component | Part Number | Qty | Unit Price | Total | Notes |
|-----------|-------------|-----|------------|-------|-------|
| ESP32 Dev Board | ESP32-DevKitC V4 | 2 | $6-8 | $12-16 | WiFi+BT built-in |
| nRF24L01+ Module | nRF24L01+ PA/LNA | 2 | $2-3 | $4-6 | Enhanced range version |
| Audio Codec | PCM5100A DAC | 1 | $3-4 | $3-4 | Receiver only |
| Audio ADC | PCM1802 ADC | 1 | $3-4 | $3-4 | Transmitter only |
| Speaker | 3W 4Ω | 1 | $2-3 | $2-3 | For receiver |
| Antenna | 2.4GHz PCB/Whip | 4 | $1 | $4 | Spare antennas |
| Capacitors | 10μF, 0.1μF | 10 | $0.10 | $1 | Power decoupling |
| Headers | 2.54mm pitch | 20 | $0.50 | $10 | Connections |
| Breadboard | Standard | 2 | $3 | $6 | Prototyping |
| Jumper Wires | M-M, M-F, F-F | 3 sets | $5 | $15 | Various lengths |
| USB Cable | Micro-USB | 2 | $2 | $4 | Programming/power |
| **Total** | | | | **$63-75** | Per 2-device system |

### Alternative: Minimal Test Setup
For initial testing without audio:

| Component | Part Number | Qty | Price | Notes |
|-----------|-------------|-----|-------|-------|
| ESP32 Dev Board | ESP32-DevKitC V4 | 2 | $12-16 | Core processors |
| nRF24L01+ | Standard version | 2 | $3-4 | Basic modules |
| Breadboard + Jumpers | - | 1 set | $10 | Prototyping |
| **Total** | | | **$25-30** | Data-only testing |

## Microcontroller Comparison

### Option 1: ESP32 (RECOMMENDED FOR DEVELOPMENT)

**Pros:**
- Dual-core Tensilica LX6 @ 240 MHz
- Built-in WiFi + Bluetooth Classic + BLE
- 520 KB SRAM, 4 MB Flash typical
- Rich peripheral set (I2S, SPI, I2C, UART)
- Arduino and ESP-IDF support
- Very affordable ($6-8 per module)
- Active community support

**Cons:**
- Higher power consumption (~80mA active)
- Larger package than some alternatives
- RF interference between WiFi/BT and external 2.4GHz needs management

**Best For:**
- Rapid prototyping
- Development and testing
- Applications with USB/battery power
- Cost-sensitive projects

**Recommended Modules:**
- ESP32-DevKitC V4 (development)
- ESP32-WROOM-32 (production)
- ESP32-WROVER (extra RAM for audio buffering)

### Option 2: nRF52840

**Pros:**
- ARM Cortex-M4 @ 64 MHz
- Best-in-class BLE performance
- Ultra-low power (~6mA/MHz active)
- Built-in NFC
- Excellent RF characteristics
- Arduino and Zephyr RTOS support

**Cons:**
- No WiFi (not needed for this project)
- More expensive ($10-15 per module)
- Lower clock speed limits DSP capabilities
- External RF module still needed for audio

**Best For:**
- Battery-powered production devices
- Low-power applications
- When BLE is primary wireless interface

**Recommended Modules:**
- Nordic nRF52840-DK (development kit)
- Adafruit Feather nRF52840 Express
- Seeed Studio XIAO nRF52840

### Option 3: STM32 + External BLE

**Pros:**
- Wide range of performance options
- Excellent analog peripherals (ADCs, DACs)
- Deterministic real-time performance
- Industrial temperature ranges available
- Multiple vendors (ST, NXP, TI, etc.)

**Cons:**
- Most complex option
- Requires separate BLE module
- Higher development effort
- More expensive overall

**Best For:**
- Production designs with specific requirements
- High-volume manufacturing
- When maximum control is needed

**Example Configuration:**
- MCU: STM32F401 (Cortex-M4 @ 84MHz)
- BLE: BlueNRG-MS or HM-10
- Cost: ~$15-20 total per device

## RF Module Selection

### nRF24L01+ Family (RECOMMENDED)

**Standard Version:**
- Power: +0 dBm (1 mW)
- Range: ~30-50m indoor
- Price: $1-2
- Use case: Short-range testing

**PA+LNA Version:**
- Power: +20 dBm (100 mW)
- Range: ~200-500m outdoor
- Price: $2-3
- Use case: Extended range applications
- Note: Requires 3.3V @ 120mA peak

**Key Specifications:**
- Frequency: 2.4-2.525 GHz
- Data Rate: 250 kbps, 1 Mbps, 2 Mbps
- Modulation: GFSK
- Interface: SPI (up to 10 MHz)
- Supply: 1.9-3.6V

**Channel Configuration:**
```cpp
// 2450 MHz = Channel 50
radio.setChannel(50);
radio.setDataRate(RF24_2MBPS);
radio.setPALevel(RF24_PA_HIGH);  // or RF24_PA_LOW for standard
```

### Alternative: CC2500

**Specifications:**
- Frequency: 2.4-2.4835 GHz
- Data Rate: Up to 500 kbps
- Power: +10 dBm max
- Interface: SPI

**Pros:**
- Texas Instruments quality
- Good documentation
- Configurable parameters

**Cons:**
- Lower data rate than nRF24L01+
- Less common in hobbyist market
- Slightly more expensive

**Use Case:** When nRF24L01+ availability is an issue

### Alternative: APX80 (2.4GHz)

**Specifications:**
- Frequency: 2.4 GHz ISM
- Data Rate: Up to 1 Mbps
- Integrated antenna option

**Pros:**
- Compact form factor
- Lower power consumption

**Cons:**
- Less documentation
- Smaller community support

## Audio Codec Options

### For Transmitter (ADC)

#### Option 1: PCM1802 (RECOMMENDED)
- Resolution: 24-bit
- Sample Rate: Up to 192 kHz
- SNR: 103 dB
- Interface: I2S
- Price: $3-4

#### Option 2: INMP441 (MEMS Microphone)
- Digital output (I2S/PDM)
- Built-in ADC
- Omnidirectional
- Price: $2-3
- Use case: Voice/simpler audio

#### Option 3: ESP32 Internal ADC
- 12-bit SAR ADC
- Sample Rate: Up to 200 ksps
- Price: Free (built-in)
- Quality: Limited, suitable for testing only

### For Receiver (DAC)

#### Option 1: PCM5100A (RECOMMENDED)
- Resolution: 32-bit
- Sample Rate: Up to 384 kHz
- THD+N: -93 dB
- Interface: I2S
- Price: $3-4
- Includes headphone amp

#### Option 2: MAX98357A
- I2S input
- Class D amplifier
- 3W into 4Ω
- Price: $3-4
- Direct speaker drive

#### Option 3: ESP32 Internal DAC
- 8-bit resolution
- Two channels
- Price: Free (built-in)
- Quality: Poor, testing only
- Workaround: Use I2S + external DAC

## ESP32 Pin Allocation

### Transmitter Pinout
```cpp
// nRF24L01+ Connection
#define NRF_CE    5   // GPIO 5
#define NRF_CSN   15  // GPIO 15
#define NRF_MOSI  23  // GPIO 23 (VSPI)
#define NRF_MISO  19  // GPIO 19 (VSPI)
#define NRF_SCK   18  // GPIO 18 (VSPI)

// Audio ADC (PCM1802)
#define ADC_BCK   26  // Bit Clock
#define ADC_LRCK  25  // Word Select
#define ADC_DATA  35  // Data In (GPIO 35 input only)

// MIDI Input (optional)
#define MIDI_RX   16  // UART2 RX
#define MIDI_TX   17  // UART2 TX

// Status LED
#define LED_PIN   2   // GPIO 2 (built-in LED on most boards)
```

### Receiver Pinout
```cpp
// nRF24L01+ Connection (same as TX)
#define NRF_CE    5
#define NRF_CSN   15
#define NRF_MOSI  23
#define NRF_MISO  19
#define NRF_SCK   18

// Audio DAC (PCM5100A)
#define DAC_BCK   26  // Bit Clock
#define DAC_LRCK  25  // Word Select
#define DAC_DATA  35  // Data Out (use I2S)

// Speaker Amplifier (if using MAX98357A)
#define AMP_SD    32  // Shutdown pin
#define AMP_BCK   26
#define AMP_WS    25
#define AMP_DIN   35

// Status LED
#define LED_PIN   2
```

### Important Notes:
1. **Power Supply**: nRF24L01+ PA/LNA requires 100mA+ peaks
   - Use dedicated 3.3V LDO or buck converter
   - Add 10μF + 0.1μF decoupling capacitors near module
   - Do not power from ESP32's 3.3V pin directly

2. **SPI Speed**: nRF24L01+ supports up to 10 MHz SPI
   - Start with 1 MHz for debugging
   - Increase to 8-10 MHz for production

3. **Antenna Placement**: Keep antennas away from metal objects
   - Minimum 2cm clearance recommended
   - Orient antennas vertically for best range

## Power Management

### Transmitter Power Budget
| Component | Current (avg) | Current (peak) | Notes |
|-----------|---------------|----------------|-------|
| ESP32 | 80 mA | 250 mA | WiFi/BT active |
| nRF24L01+ (TX) | 15 mA | 120 mA | PA+LNA version |
| Audio ADC | 20 mA | 25 mA | PCM1802 |
| **Total** | **115 mA** | **395 mA** | At 3.3V = ~1.3W peak |

### Receiver Power Budget
| Component | Current (avg) | Current (peak) | Notes |
|-----------|---------------|----------------|-------|
| ESP32 | 80 mA | 250 mA | WiFi/BT active |
| nRF24L01+ (RX) | 15 mA | 40 mA | Receive mode |
| Audio DAC | 25 mA | 50 mA | PCM5100A |
| Speaker Amp | 50 mA | 500 mA | Depends on volume |
| **Total** | **170 mA** | **840 mA** | At 3.3V = ~2.8W peak |

### Power Supply Recommendations
- **Input**: 5V USB or LiPo battery (3.7V nominal)
- **3.3V Regulator**: AMS1117-3.3 or similar (1A minimum)
- **Capacitors**: 
  - 100μF electrolytic at input
  - 10μF ceramic near each RF module
  - 0.1μF ceramic at each IC power pin

## Enclosure Considerations

### Prototype Phase
- Use plastic project boxes (100x60x25mm minimum)
- Mount antennas externally or use u.FL connectors
- Ensure ventilation for heat dissipation

### Production Design
- Injection-molded plastic enclosure
- Internal PCB antenna or ceramic antenna
- EMI shielding considerations
- User interface (buttons, LEDs, charging port)

## Where to Buy

### Components (US Suppliers)
- **Adafruit**: ESP32, breakouts, excellent tutorials
- **SparkFun**: Similar to Adafruit, good quality
- **Digi-Key**: Full component selection, fast shipping
- **Mouser**: Professional components, no minimum
- **Amazon**: Cheap ESP32 clones, variable quality

### nRF24L01+ Modules
- **Banggood/AliExpress**: Very cheap ($1-2), long shipping
- **eBay**: Moderate price, faster than China direct
- **Local distributors**: Higher price, immediate availability

### Recommended Starter Kit Sources
1. ESP32 + nRF24L01+ bundle on Amazon (~$25)
2. Adafruit ESP32 Feather + accessories (~$40)
3. Individual components from Digi-Key/Mouser

## Next Steps

1. **Order Components**: Start with minimal test setup
2. **Verify Hardware**: Test each module individually
3. **Build Prototype**: Assemble on breadboard
4. **Test Communication**: Verify RF link before adding audio
5. **Iterate**: Refine based on testing results

---

*Version: 0.1*
*Last Updated: Project Initiation*
