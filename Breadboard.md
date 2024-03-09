With the [Olimex ENC28J60-H](https://www.digikey.com/en/products/detail/olimex-ltd/ENC28J60-H/3471433) working, now it's time to wire up the [enc28j60-i-sp](https://www.digikey.com/en/products/detail/microchip-technology/enc28j60-i-sp/1680061). [tahull's](https://tahull.github.io) [enc28j60-breakout](https://tahull.github.io/projects/pcb/enc28j60-breakout.html#intro) was extremely helpful figuring out the wiring schematic (but in hindsight the olimex [schematic](https://www.olimex.com/Products/Modules/Ethernet/ENC28J60-H/resources/ENC28J60-sch.gif) was just as helpful)

![image](https://github.com/firien/pico-contact-sensor/assets/58729/c3844dfa-e589-4c2f-b21e-53e30abba892)

# BOM

|Tag|Qty|Value|Part|
|---|---|---|---|
|R1-2|2|330Ω?||
|R3|1|2.32kΩ|[MFR-25FBF52-2K32](https://www.digikey.com/en/products/detail/yageo/MFR-25FBF52-2K32/13082)|
|R4-7|4|49.9Ω|[RNF14FTD49R9](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RNF14FTD49R9/1682301)|
|J1|1||[0826-1L1T-57-F](https://www.digikey.com/en/products/detail/bel-fuse-inc/0826-1L1T-57-F/2107996)|
|J2|||Pinouts 21-40 on Pi Pico|
|J3|1||[VR05S05](https://www.digikey.com/en/products/detail/xp-power/VR05S05/13147728)|
|U1|1||[ENC28J60-I/SP](https://www.digikey.com/en/products/detail/microchip-technology/ENC28J60-I-SP/1680061)|
|C1|1|10µF|[C324C106K3R5TA](https://www.digikey.com/en/products/detail/kemet/C324C106K3R5TA/6562361)|
|C2&3|2|25pF|[S250K25SL0N63L6R](https://www.digikey.com/en/products/detail/vishay-beyschlag-draloric-bc-components/S250K25SL0N63L6R/2832737)|
|C5-8|4|0.1µF|[C320C104K5R5TA7317](https://www.digikey.com/en/products/detail/kemet/C320C104K5R5TA7317/6562447)|
|C6|1|22µF|[ESW226M010AC3AA](https://www.digikey.com/en/products/detail/kemet/ESW226M010AC3AA/13176601)|
|C7|1|10µF|[ESL106M050AC3AA](https://www.digikey.com/en/products/detail/kemet/ESL106M050AC3AA/13176209)|
|Y1|1|25MHz|[ABL-25.000MHZ-B2F](https://www.digikey.com/en/products/detail/abracon-llc/ABL-25-000MHZ-B2F/675245)|
|FB1|1||[B-1](https://www.digikey.com/en/products/detail/kemet/B-1/10442415)|


I originally tried using [UA78M05IDCYR](https://www.digikey.com/en/products/detail/texas-instruments/UA78M05IDCYR/706596) to go from `24V` -> `5V`, but the leads very quickly melted off, so I went with [VR05S05](https://www.digikey.com/en/products/detail/xp-power/VR05S05/13147728).