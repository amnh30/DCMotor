# DC Motor with Push Button

Runs a DC motor and stops it while a push button is held. The motor is driven
through a transistor on PD6; the button sits on PD3 with a pull-up.

## Hardware

- Motor drive: PD6.
- Button: PD3 (active low).
- Target: AVR ATmega32 at 8 MHz.

## Structure

- `Main.c` — motor on, then a nested loop that keeps reading PD3 and holds the
  motor off until the button is released.
- `MDIO/` — the DIO driver used by every project in this series
  (`MDIO_Interface.h`, `MDIO_Config.h`, `MDIO_Private.h`, `MDIO_Program.c`, plus
  `BIT_MATH.h` and `STD_Types.h`).
- `BIT_MATH.h`, `STD_Types.h` — copies at the project root.
- `.cproject`, `.project`, `.settings/` — Eclipse AVR project files.

## Build and run

```sh
avr-gcc -mmcu=atmega32 -DF_CPU=8000000UL -Os -I. -o main.elf Main.c MDIO/MDIO_Program.c
avr-objcopy -O ihex main.elf main.hex
avrdude -c usbasp -p m32 -U flash:w:main.hex
```

## License

MIT, see [LICENSE](LICENSE).
