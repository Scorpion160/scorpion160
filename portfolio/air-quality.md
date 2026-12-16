# Air Quality Monitoring

**Embedded instrumentation · Academic prototype**

I used an STM32 to bring together an MQ-135 gas sensor and a DHT11 temperature and humidity sensor. A Python interface displays readings sent over a serial connection. The firmware also changes LED brightness using PWM so changes are visible at the device.

The project covers firmware, PCB design and enclosure design. I use the gas sensor output to compare trends. Reporting a specific CO₂ concentration would require calibration against a reference instrument.

[All projects](README.md) · [Profile](../README.md)
