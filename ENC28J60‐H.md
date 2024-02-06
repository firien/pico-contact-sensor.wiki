Now that I have a pico with Rust doing the bare minimum, it's off to Ethernet land. On a whim I ordered a [enc28j60-i-sp](https://www.digikey.com/en/products/detail/microchip-technology/enc28j60-i-sp/1680061) for a breadboard. At this point, I have no idea how this chip will "talk" to the pico…

A friend tells me they "talk" via [SPI](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface). Great, let's wire this fucker up.

OK, turns out you need a whole bunch of shit to wire up the ENC28J60. Crystal Oscillators, ferrite beads, etc. So I took the easy way out and ordered a ENC28J60 breakout board: The [Olimex ENC28J60-H](https://www.digikey.com/en/products/detail/olimex-ltd/ENC28J60-H/3471433) 

I found an old rust driver for the [ENC28J60](https://github.com/japaric/enc28j60), but with recent [pull requests](https://github.com/japaric/enc28j60/pull/6) incorporating [smoltcp](https://github.com/smoltcp-rs/smoltcp) - with examples that looked stupid simple: [`example.rs`](https://github.com/japaric/enc28j60/blob/81e8c75524b739f8b1547dee3d3fbe7629a163ca/examples/smoltcp.rs)


[TODO: SVG wiring diagram]

Previously I had been dragging `*uf2` files into the pico USB drive on the Mac, but it was not fun continuously unplugging, and replugging in (hold BOOTSEL!) - I wanted something better. Enter [Getting started with Raspberry Pi Pico](https://datasheets.raspberrypi.com/pico/getting-started-with-pico.pdf) - see Chapter 5. Flash Programming with SWD. Using only the pico debug port and a Pi4. I was able to load `*elf` files (no more converting to *uf2) directly onto pico, and didn't have to unplug it to load new code.

Much to my shock and amazement, I had this splitting out a web page really quickly.

On the [enc28j60-h](https://github.com/firien/pico-contact-sensor/releases/tag/enc28j60-h) tag I have the pico at `192.0.2.10` spitting out a json payload based on contact sensor.
