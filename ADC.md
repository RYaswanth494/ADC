# ADC (Analog-to-Digital Converter) - Complete Subtopic List

## 1. Basics
- 1.1 Analog vs digital signals
- 1.2 What an ADC does, with block diagram
- 1.3 Applications (sensors, audio, instrumentation, communication)
- 1.4 Three steps: sampling, quantization, encoding
- 1.5 Resolution (bits) and number of levels (2^N)
- 1.6 Full-scale range
- 1.7 Reference voltage (Vref): internal vs external, effect on accuracy
- 1.8 LSB (step size) and formula
- 1.9 ADC transfer function (ideal staircase)
- 1.10 Unipolar vs bipolar input
- 1.11 Output coding: straight binary, two's complement, offset binary
- 1.12 Converting ADC counts to voltage and physical units

## 2. Sampling
- 2.1 Sampling rate and sampling period
- 2.2 Nyquist theorem
- 2.3 Aliasing
- 2.4 Anti-aliasing filter
- 2.5 Oversampling and undersampling
- 2.6 Sample-and-hold circuit (sampling capacitor, acquisition time)
- 2.7 Aperture time and aperture jitter

## 3. ADC Architectures
- 3.1 Flash (parallel)
- 3.2 Successive Approximation (SAR): working step by step, internal DAC
- 3.3 Sigma-Delta (ΔΣ): modulator, noise shaping, decimation filter
- 3.4 Pipeline
- 3.5 Dual-slope / integrating
- 3.6 Counter / ramp type
- 3.7 Tracking ADC
- 3.8 Time-interleaved ADC
- 3.9 Comparison table: speed, resolution, power, cost

## 4. Static Errors
- 4.1 Quantization error
- 4.2 Offset error
- 4.3 Gain error
- 4.4 INL (Integral Non-Linearity)
- 4.5 DNL (Differential Non-Linearity)
- 4.6 Missing codes
- 4.7 Monotonicity
- 4.8 Temperature drift

## 5. Dynamic Performance
- 5.1 Quantization noise and ideal SNR (6.02N + 1.76 dB)
- 5.2 SNR
- 5.3 SINAD
- 5.4 THD
- 5.5 SFDR
- 5.6 ENOB (effective number of bits)
- 5.7 Dynamic range
- 5.8 Settling time
- 5.9 Dithering

## 6. Noise Sources
- 6.1 Thermal noise
- 6.2 Reference noise
- 6.3 Power supply noise and PSRR
- 6.4 Clock jitter
- 6.5 Digital switching noise (crosstalk)

## 7. Analog Front End (Input Side)
- 7.1 Single-ended vs differential inputs
- 7.2 Input impedance vs source impedance
- 7.3 Driving the ADC input (buffer / op-amp)
- 7.4 Signal conditioning: amplification, attenuation, level shifting
- 7.5 Filtering (low-pass, RC filter at input)
- 7.6 Input protection: clamping diodes, overvoltage
- 7.7 Ratiometric measurement

## 8. Digital Interfaces
- 8.1 SPI
- 8.2 I²C
- 8.3 Parallel interface
- 8.4 Chip select, clock, and data timing
- 8.5 Conversion start, busy, and data-ready signals

## 9. ADC in Microcontrollers
- 9.1 Built-in SAR ADC in Arduino, STM32, ESP32, PIC
- 9.2 ADC resolution and Vref settings
- 9.3 ADC clock and prescaler
- 9.4 Sampling time configuration
- 9.5 Conversion modes: single, continuous, scan
- 9.6 Multi-channel ADC and input multiplexer
- 9.7 Triggering: software, timer, external
- 9.8 Polling vs interrupt vs DMA
- 9.9 Conversion time and throughput calculation
- 9.10 ADC non-linearity issues (e.g., ESP32 ADC)
- 9.11 Averaging and oversampling in software

## 10. Practical Sensor Examples
- 10.1 Potentiometer
- 10.2 Thermistor / NTC
- 10.3 LDR
- 10.4 LM35 / analog temperature sensor
- 10.5 Current sensor
- 10.6 Battery voltage measurement using a voltage divider

## 11. Design Considerations
- 11.1 Choosing an ADC for an application
- 11.2 Resolution vs accuracy
- 11.3 Noise reduction techniques
- 11.4 Grounding: analog ground vs digital ground
- 11.5 Power supply decoupling
- 11.6 PCB layout for ADC
- 11.7 Multiplexed (multi-channel) ADCs

## 12. Calibration and Testing
- 12.1 Offset calibration
- 12.2 Gain calibration
- 12.3 Software calibration
- 12.4 Histogram test
- 12.5 FFT test
- 12.6 Reading datasheet specifications
