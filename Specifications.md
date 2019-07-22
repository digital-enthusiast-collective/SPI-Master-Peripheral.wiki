# Specifications
This page will describe in greater details the inner workings of the SPI module and its components.

## Data Transfer
The SPI module uses a simple buffer to store and send information at the same time. To do this, the Master must have a shift buffer of the designated word length, 8 bits for instance, while the slave must have the same configuration. The Master places its most significant bit the MOSI wire while the Slave places his least significant bit to the MISO wire. Both interfaces perform a shift 