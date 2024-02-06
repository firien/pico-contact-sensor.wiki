Starting out, I know I wanted to avoid C programming. I remember hearing about Rust way back when it first came out, and immediately assumed it would be a dead language in 5 years. 
But, throughout the intervening years, I kept seeing posts about it, and lo and behold it’s still alive (and thriving? I have no idea) - So I decided Rust was my embedded program language (hill to die on?).

I got setup via [Programming the Raspberry Pi Pico with Rust](https://www.alexdwilson.dev/how-to-program-raspberry-pi-pico-with-rust). This really helped setting up rust on my computer. I started out on a Pi4 (no desktop) but finding the pico as a USB drive in the terminal was a pain. So I switched over to a Mac and was able to quickly drop `*.uf2` builds into pico USB drive.  

On the [rust](https://github.com/firien/pico-contact-sensor/releases/tag/rust) tag I was building `*uf2` via `cargo build --target thumbv6m-none-eabi`. A button on GPIO16 is setup to mock a contact sensor. Press the button and internal LED turns on.

https://github.com/firien/pico-contact-sensor/blob/6bd9e6b676c6c6af25180fd30e6e33b9984296e8/blinky.rs#L93

