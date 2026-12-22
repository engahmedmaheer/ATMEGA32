# ATmega32 Drivers and Smart Glove

Bare-metal C drivers for the **ATmega32** (AVR), and a smart glove that turns finger movements into phrases.

## Smart glove

An assistive device for deaf users. Flex sensors on the fingers are read through the ADC, and the matching phrase appears on a character LCD, such as "Get me some water to drink!"

The Eclipse project is in [Glovesofdeaf.rar](Glovesofdeaf.rar), including an EEPROM driver over I2C (TWI).

## Drivers

[Drives.rar](Drives.rar) contains drivers and test programs:

| Area | Modules |
|---|---|
| Input and output | Character LCD, keypad |
| Analog | ADC, flex sensor |
| Timing | Timers, hardware and software input capture, watchdog |
| Interrupts | Global and external interrupts |
| Communication | USART |

## Author

Ahmed Maher, mechatronics and embedded systems engineer
