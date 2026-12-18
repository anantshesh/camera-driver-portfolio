# Interview Prep

This section grows as I learn. It is also my own refresher.

## Sections to build

- **Concept cards:** one question, a short answer, and the follow-ups an interviewer might ask
- **Cheat sheets:** I2C, SPI, device tree syntax, V4L2 ioctls, MIPI CSI-2 basics
- **Debugging stories:** "sensor wouldn't stream" style write-ups in situation / investigation / fix / lesson format
- **System design:** camera pipeline from sensor to application
- **Behavioral:** stories from 5 years of camera software work (no proprietary details)

## Example card format

??? question "What does `probe()` do in a Linux driver?"
    Called when the kernel matches a device (by device tree `compatible`, I2C ID table, etc.) to the driver.
    It allocates resources, maps or configures the hardware, and registers the device with its subsystem.

    **Likely follow-ups:** What happens if probe returns `-EPROBE_DEFER`? How does `devm_*` cleanup work?
