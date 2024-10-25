# Firmware

- [ ] Pure white screen test pattern for testing purity
  - Seems to cause a rolling sync issue as is
- [ ] Provide the ability for users to easily embed custom test pattern images into firmware
- [ ] Simple video support
  - For scrolling images, we can potentially scroll a single wrapped image in a loop by rolling the offset 
- [ ] Improve colour palette balance/spread
  - Current palette is based on the Atari 7800 palette and comes with the same limitations

# Hardware 

- [ ] Develop small SMD component PCB design variant that can be assembled by JLCPCB
  - Replacing the entire LOLIN D32 dev board with a 7x7mm ESP32-PICO-D4 and CH340 USB circuitry
- [ ] Develop LiPo/other battery PCB design variant to leverage the rechargeable battery support of the D32