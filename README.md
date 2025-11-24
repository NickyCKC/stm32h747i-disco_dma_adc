# 13/11/2025 
# By Nicholas Chang

# STM32H747XIH6 – Dual-Channel 250 kS/s ADC + USB CDC Data Acquisition Firmware

This project implements a high-speed dual-channel ADC acquisition system on the STM32H747XIH6 MCU.
It continuously samples two analog inputs at 250,000 samples per second (250 kS/s) using hardware-timer-triggered ADC conversions with DMA into memory buffers, and exposes a USB CDC (Virtual COM Port) for future data streaming.

The project is designed to acquire AFCI (Arc Fault Circuit Interrupter) analog signals from two channels for later processing.

To enable USB CDC, change jumper from STlk to HS on JP6, then connect micro usb to CN1 (USB OTG_HS).

---

## ⭐ Features

**✔ Two ADC Inputs**
A0 → PA4 → ADC1_INP18
A1 → PF10 → ADC3_INP6

**✔ High-Speed ADC Configuration**
Sampling rate: 250,000 samples per second
Trigger source: TIM3 TRGO UPDATE
Resolution: 16-bit
Sampling time: 1.5 cycles
Buffer size per channel: 2048 samples
DMA: Circular mode, one buffer per ADC

**✔ USB CDC Enabled**
Enumerates as a Virtual COM Port
Supports future real-time data streaming

**✔ Timer Configuration**
TIM3 configured with:
Prescaler = 0
Period = 799
Timer clock: 200 MHz
→ Output update event = 250 kHz
TIM3 drives ADC external trigger
Use oscilloscope on resistor next to LED1 to verify sampling rate

---

## 📡 Hardware Connections

**Arduino Pin	MCU Pin	ADC Peripheral	Purpose**
A0	PA4	ADC1_INP18	AFCI Signal Channel 1
A1	PF10	ADC3_INP6	AFCI Signal Channel 2
CN8 GND	GND	–	Oscilloscope ground

---

## ⚙️ How It Works

**1. Timer-Triggered ADC Sampling**
TIM3 runs at 250 kHz and generates TRGO UPDATE pulses.
Both ADC1 and ADC3 are externally triggered on the rising edge of this event.
Each trigger = 1 sample → 250k samples/s.

**2. DMA Double-Buffered Data Capture**
Each ADC writes conversion results directly into:
adc1_buffer[2048]
adc3_buffer[2048]
DMA uses circular mode, so sampling never stops.
Half and full buffer callbacks for further analysis.

**3. USB CDC (Virtual COM Port)**
MX_USB_DEVICE_Init() enables USB device mode.
The firmware prepares the system for later streaming of ADC data over USB.

---

## 🔧 Building & Flashing Instructions

Because the STM32H747 is a dual-core (CM7 + CM4) MCU, flashing order matters.
1. Build CM7 first
Project → Build (CM7)
2. Build CM4 second
Project → Build (CM4)
3. Debug sequence
Start debugging CM4 first
Then start debugging CM7
This ensures proper boot order and shared peripheral setup between cores.

---

## 🧪 How to Verify the ADC is Working

**Test A — Verify ADC Reads**
Connect 3.3 V to PA4 (A0)
Connect GND to PF10 (A1)
Start debugging
Add these variables to Live Expressions:
adc1_buffer
adc3_buffer
Expected:
adc1_buffer ≈ full-scale 16-bit (~65535)
adc3_buffer ≈ near zero

**Test B — Verify 250 kS/s Sampling Rate (Oscilloscope Test)**
Connect oscilloscope's crocodile GND pin to board's GND, and oscilloscope's probe to resistor next to LED1
250000 samples/second
2048 buffer size
Time for buffer to fill up = 2048/250000 = 8.192ms
To measure period of LED1 toggling, look between 2 rising edges of pulse.
Timer period = 2 x Time for buffer to fill up = 2 x 8.192 = 16.384ms

---

## 📁 Project Structure Overview

main.c
ADC init
TIM3 init
DMA + callbacks
USB CDC init
stm32h7xx_hal_msp.c
ADC pin mappings (PA4, PF10)
DMA stream setup for ADC1 and ADC3
usb_device.c / usbd_cdc_if.c
USB CDC core and transmit functions

---

## 📌 Notes

ADC uses external trigger mode; do not enable continuous mode.

---

## 🎉 Project Summary

**This firmware implements a professional-grade, synchronized, dual-channel high-speed data acquisition pipeline using the STM32H747’s advanced peripherals:**
250 kS/s ADC sampling
Hardware-timed conversions
DMA circular buffering
USB CDC communication
Dual-core (CM7 + CM4) boot sequence
It is suitable for AFCI signal capture and further real-time analysis.
