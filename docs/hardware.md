# Hardware

## Owned

| Item | Use |
|------|-----|
| BeagleBone Black Rev C | Main platform for Months 1 and 2 (AM335x: I2C, SPI, UART, GPIO, overlays) |
| USB logic analyzer | Decode I2C/SPI with PulseView or sigrok and verify driver traffic |
| FT232RL USB-TTL | Serial console for boot logs and kernel panics (3.3V!) |
| MPU-6050 | I2C sensor driver practice (WHO_AM_I, power management, config registers) |
| BMP280 | I2C/SPI sensor, first hello-world (chip ID register) |
| 8-channel 10-bit SPI ADC (DIP-16) | SPI practice; confirm the part number from the chip marking |
| NodeMCU V3, relay module, 2 breadboards, wires | Secondary; possible fake I2C device or data logger |

## Borrowed / to acquire

| Item | Plan |
|------|------|
| Raspberry Pi (model TBD) | Borrowed; needed from Month 3. Use my own microSD card |
| Camera module (IMX219 preferred) | Buy by end of Month 2; check CSI cable for the Pi model |

## Safety notes

- BeagleBone GPIO is **3.3V only**. Check that each module's logic and pull-ups are 3.3V before connecting.
- Set the FT232RL jumper to 3.3V.
