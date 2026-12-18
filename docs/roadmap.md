# Roadmap

Time budget: 1 to 2 hours a day. One capstone project instead of wide, shallow coverage.
Dates assume a start in the week of 21 Dec 2026; shift as needed.

## Month 1: Foundations (BeagleBone)

- [ ] **Week 1:** Set up the BBB with serial console (FT232RL, 3.3V), boot, log in, `dmesg`. Get the site live.
- [ ] **Week 2:** C refresher: pointers, structs, bit manipulation, `volatile`, memory layout. Small exercises.
- [ ] **Week 3:** `i2c-tools` against BMP280 and MPU-6050. Read chip ID registers. Verify every transaction on the logic analyzer.
- [ ] **Week 4:** Build and load a hello-world kernel module. Write a simple character driver. Use `printk` and `dmesg`.

## Month 2: Device trees and the driver model

- [ ] Device tree syntax, overlays, how the kernel matches drivers to hardware
- [ ] Platform and I2C drivers: `probe`, `remove`, `regmap`, GPIO, clocks, regulators
- [ ] **Project 1:** I2C client driver for MPU-6050 or BMP280 with your own overlay (sysfs or IIO interface)
- [ ] SPI: userspace `spidev` with the ADC, then a small kernel SPI driver
- [ ] Order the camera module (IMX219) by the end of this month
- [ ] Start reading the upstream `imx219` driver next to its datasheet

## Month 3: Camera theory plus Raspberry Pi

- [ ] MIPI CSI-2: lanes, packets, data types, clock modes
- [ ] V4L2 core concepts, media controller, sub-devices, pads and links
- [ ] Get the borrowed Pi running on your own microSD card, camera detected, `media-ctl` and `v4l2-ctl` working
- [ ] Read the `imx219` driver line by line

## Month 4: Capstone sensor driver

- [ ] Write or substantially modify a V4L2 sensor sub-device driver on the Pi
- [ ] Register sequences, modes, exposure and gain controls, stream on and off, device tree description
- [ ] Capture frames; document the bring-up debugging story with logic analyzer captures

## Month 5: Polish and differentiate

- [ ] README, design write-up and blog post for the capstone
- [ ] Optional: small patch to `linux-media` (docs or cleanup)
- [ ] Connect it to QNX/Qualcomm experience (concepts only, nothing proprietary)
- [ ] Update resume and LinkedIn
- [ ] Shortlist target companies and roles

## Month 6 (or final weeks): Interview prep

- [ ] OS and kernel fundamentals: interrupts, DMA, memory, concurrency, synchronization
- [ ] C and C++ questions
- [ ] Camera pipeline system design
- [ ] Mock interviews: technical and behavioral

## Weekly rhythm

- **Weekdays:** short reading, tutorials and small experiments
- **Weekends:** one longer block on the main project
- **Friday or Sunday:** 10-minute progress log entry
