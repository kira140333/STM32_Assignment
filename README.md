# STM32_Peripheral Driver Assignment
STM32F401RE bare-metal peripheral drivers (GPIO, SPI, USART, I2C)

## Driver Repository Used
https://github.com/ghostcoder911/STM32F446RE_Drivers

## Peripherals Covered
- GPIO — button press toggles LED using EXTI interrupt
- USART — button press sends message to serial terminal over USART2
- SPI — test pattern sent over SPI2, confirmed via USART2
- I2C — BMP280 temperature sensor read over I2C1, printed via USART2

## Files
- `Driver_Analysis_Complete.pdf` — analysis of all 4 drivers
- `Submission_Document.pdf` — full submission with video link and timestamps
- `STM32_Drivers_Project.zip` — STM32CubeIDE project code for all 4 examples

- ## Video Demonstration
https://youtube.com/shorts/NOAkwP1DGS4

| Timestamp | Demo |
|---|---|
| 0:00 | GPIO — button toggles LED |
| 0:35 | USART — button prints to serial terminal |
| 1:20 | SPI — test pattern sent over SPI2 |
