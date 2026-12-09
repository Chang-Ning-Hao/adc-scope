# RGT6 ADC Web Scope

Browser oscilloscope for the RGT6 STM32L496 ADC board.

**Open:** https://chang-ning-hao.github.io/adc-scope/

1. Use Chrome or Edge on a desktop (Web Serial is required).
2. Plug the board in over USB (CH343 USB-UART).
3. Click 「連線」 and pick the board's COM port.

The board streams raw ADC1 samples (uint16 little-endian, 8 kHz) at 3 Mbps.
The page talks to the serial port locally in your browser; no data is sent anywhere.
CSV recording timestamps use this PC's clock.
