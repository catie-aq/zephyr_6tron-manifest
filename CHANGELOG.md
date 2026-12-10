# Changelog

## [Unreleased]

### Changed

- Use DIO2 to drive the RF switch (`dio2-tx-enable`) and enable the internal LDO regulator (`regulator-ldo`) in `Zest_Radio_LoRa868` shield.

## [4.5.0+202611] - 20261112

### Added

- Add support for `Zest_Sensor_IMU` versions 1.0.2, 3.0.0, 3.1.0 and 4.0.0.
- Add support for `Zest_Adapter_Shield`.

### Changed

- Rename `I2C1` pins to `I2C` in `sixtron-bus` connector.
- Fix I2C communication in `st-stsafe-a1xx` driver.
- Pin `STSELib` revision to a fixed commit in `st-stsafe-a1xx` driver.
- Move ADC clock configuration (`st,adc-clock-source`, `st,adc-prescaler`) to the ADC common node for STM32 boards:
    - Zest_Core_FMLR-72
    - Zest_Core_MTXDOT
    - Zest_Core_STM32G474VE
    - Zest_Core_STM32H753ZI
    - Zest_Core_STM32L4A6RG
    - Zest_Core_STM32L562VE
- Select LPTIM1 as system timer with the `zephyr,system-timer` chosen property for `Zest_Core_FMLR-72`.
- Declare driver API structures with `DEVICE_API()` for the following drivers:
    - Bosch BNO055
    - Honeywell HPMA115
    - Maxim MAX17201
    - Microchip MCP3425
    - Microcrystal RV-8803
    - Quectel L86
    - TE Connectivity HTU21D
- Fix UART ISR for `uart_irq_update()` returning `void` in `Honeywell HPMA115` driver.
- Use unit-suffixed fuel gauge properties in `Maxim MAX17201` driver.
- Support Zephyr OS 4.5.0.

## [4.4.0+202606] - 20260618

### Changed

- Update `stselib` dependency management on `zephyr_st-stsafe-a1xx`
- Fix adc reg on `zest-core-fmlr-72`

## [4.4.0+202605] - 20260522

### Removed

- Remove ILITEK ILI9163C driver (contributed to Zephyr OS).

### Added

- Add support for `Zest_Security_SecureElement`.
- Add `full_name` field to `board.yml` for each board.
- Add `&pwr` node to devicetree to select `ldo` for `Zest_Core_STM32H753ZI`.

### Changed

- Update key security in `st-stsafe-a1xx` driver.
- Reformat `st-stsafe-a1xx` driver to Zephyr OS format.
- Reduce default SPI frequency for `Zest_Display_LCD`, `Zest_Storage_microSD` to 10MHz for better compatibility.
- Fix Battery state detection for `Microcrystal RV-8803`.
- Set default output power amplifier to `pa-boost` for `Zest_Core_FMLR-72`.
- Fix sx1272 LoRa module configuration for `Zest_Core_MTXDOT`.
- Fix GPIO configuration for the alert pin on `Zest_Battery_LiPo`.
- Fix GPIO mapping on sixtron-bus for `Zest_Core_STM32L4A6RG`.
- Support Zephyr OS 4.4.0.

## [4.3.0+202511] - 20251128

### Removed

- Remove Sensirion SCD4X driver (now supported in Zephyr OS).
- Remove Omron 2SMPB-02E driver (contributed to Zephyr OS).

### Added

- Add `st-stsafe-a1xx` support for `Zest_Security_SecureElement`.
- Add ability to select port for shield connection through devicetree preprocessor macros:
    - Zest_Adapter_Click
    - Zest_Battery_LiPo
    - Zest_Radio_WiFi
    - Zest_Sensor_IMU
- Add support for FMLR-72 integrated LED on `Zest_Core_FMLR-72`.
- Add configuration to enable DCDC regulator mode on `Zest_Core_nRF52832`.

## [4.2.0+202508] - 20250829

### Removed

- Remove AMS AS621x driver (now supported in Zephyr OS).

## [4.1.0+202505] - 20250523

### Added

- Add ability to select port for shield connection through devicetree preprocessor macros:
    - Zest_Display_LCD
    - Zest_Interface_Ethernet
    - Zest_Interface_RS232
    - Zest_Interface_RS485
    - Zest_Radio_GNSS
    - Zest_Radio_LoRa868
    - Zest_RTC_RV-8803-C7
    - Zest_Sensor_P-T-RH
    - Zest_Storage_microSD

### Changed

- Remove Sensirion SCD4x driver (now supported in Zephyr).
- Rename `rv8803` to `rv8803-catie` (rv8803 is now supported in Zephyr).
- Rename `zest_rtc_rv-8803-c7` shield to `zest_rtc_rv8803-c7`.
- Support Zephyr OS 4.1.0.
- Update Microchip MCP3425 driver API from Sensor to ADC.
- Update Quectel L86 driver with the latest API.

## [4.0.0+202502] - 20250221

### Added

- Add custom 6tron samples to explain basic api usage.
- Add FDCAN support for Zest_Core_STM32H753ZI.
- Add required `disk-name` property for Zest_Storage_microSD.
- Add high/low frequency crystal cscillator configurations for Zest_Core_nRF5340.
- Add support for Zest_Core_MTXDOT.
- Add support for shield Zest_Radio_WiFi v2.0.0.

### Changed

- Rename `zest_sensor_p_t_rh` shield to `zest_sensor-p-t-rh`.
- Fix SX1272 configuration for Zest_Core_FMLR-72.
- Fix button code for Zest_Core_nRF5340.
- Update memory partition definitions for Zest_Core_nRF5340.

## [3.7.0+202412] - 20241204

### Added

- Add ADC support for all Zest_Core using `sixtron-adc`.
- Add BNO055 and IIS2DLPC support on Zest_Sensor_IMU.
- Add PWM support for all Zest_Core using `sixtron-pwm`.
- Add SPI chip select definition for Zest_Core_nRF5340, Zest_Core_nRF52832.
- Add `sixtron-adc` and `sixtron-pwm` bindings.
- Add flash partitions and Ethernet definition for Zest_Core_STM32H753ZI.
- Add support for Bosch BNO055 sensor driver.
- Add support for ILITEK ILI9163C display driver.
- Add support for Maxim MAX17201 fuel gauge driver.
- Add support for Microcrystal AG RV-8803-C7 rtc driver.
- Add support for Quectel L86 modem driver.
- Add support for Texas Instruments TSC2003 touchscreen driver.
- Add support for Zest_Adapter_Click.
- Add support for Zest_Battery_LiPo.
- Add support for Zest_Display_LCD.
- Add support for Zest_Core_STM32L4A6RG v3.0.0.
- Add support for Zest_Core_nRF52832 v1.1.0.
- Add support for Zest_Core_nRF5340.
- Add support for Zest_Interface_RS232.
- Add support for Zest_Interface_RS485.
- Add support for Zest_RTC_RV-8803-C7.
- Add support for Zest_Storage_microSD.
- Add support for input subsystem on all Zest_Core.

### Changed

- Fix button polarity for all Zest_Core.
- Fix configuration in HTU21D driver.
- Fix compatible for shield Zest_Radio_GNSS.
- Fix Ethernet definition for Zest_Interface_Ethernet.
- Fix fdcan bus-speed deprecated properties for Zest_Core_STM32G474VE.
- Fix I2C device on sixtron bus for Zest_Core_nRF5340.
- Fix LoRa definition for Zest_Radio_LoRa868.
- Fix PWM definition for Zest_Core_STM32L4A6RG.
- Fix sensor definition for Zest_Sensor_P-T-RH.
- Fix UART configuration for Zest_Core_nRF5340.
- Fix Z_Motion BLE configuration.
- Rename ICAP pin names to ICAPT.

## [3.7.0+202408] - 20240809

### Added

- Add support for Z_Motion.

### Changed

- Support Zephyr OS 3.7.0.
- Update Zest_Core_FMLR-72 driver to Zephyr hardware model v2.
- Update Zest_Core_STM32G474VE driver to Zephyr hardware model v2.
- Update Zest_Core_STM32H753ZI driver to Zephyr hardware model v2.
- Update Zest_Core_STM32L4A6RG driver to Zephyr hardware model v2.
- Update Zest_Core_STM32L562VE driver to Zephyr hardware model v2.
- Update Zest_Core_nRF52832 driver to Zephyr hardware model v2.
- Update Z_IAQ board to Zephyr hardware model v2.
- Update AMS AS621x driver to Zephyr hardware model v2.
- Update Honeywell HPMA115 driver to Zephyr hardware model v2.
- Update Microchip MCP3425 driver to Zephyr hardware model v2.
- Update Omron 2SMPB-02E driver to Zephyr hardware model v2.
- Update Sensirion SCD4x driver to Zephyr hardware model v2.
- Update TE Connectivity HTU21D driver to Zephyr hardware model v2.

## [3.6.0+202407] - 20240703

### Added

- Add support for Zest_Core_FMLR-72.
- Add support for Zest_Core_STM32H753ZI.
- Add support for Zest_Core_STM32L562VE.
- Add support for shield Zest_Interface_Ethernet.
- Add support for shield Zest_Radio_GNSS.
- Add support for shield Zest_Radio_LoRa868.
- Add missing pre-commit configuration for Zest_Core_STM32L4A6RG.
- Add `sixtron_connector` label for Zest_Core_STM32L4A6RG.
- Add Zest_Core_STM32L4A6RG metadata for test runner.
- Add README for shield Zest_Radio_GNSS.

### Changed

- Fix Honeywell HPMA115 driver initialization.
- Update pre-commit configuration for shield Zest_Radio_GNSS.

## [3.6.0+202404] - 20240426

### Added

- Add support for Zest_Core_nRF52832.
- Add support for Zest_Core_STM32G474VE.
- Add support for Z_IAQ.
- Add support for Microchip MCP3425 ADC.
- Add support for Omron 2SMPB-02E pressure sensor.
- Add 2SMBP-02E pressure sensor driver to Zest_Sensor_P-T-RH.
- Add DS18B20 temperature sensor driver to Zest_Sensor_P-T-RH.
- Add CI to auto update the manifest.

## [3.5.0+202402] - 20240221

_Initial release._

[3.5.0+202402]: https://github.com/catie-aq/zephyr_6tron-manifest/releases/tag/v3.5.0+202402
[3.6.0+202404]: https://github.com/catie-aq/zephyr_6tron-manifest/releases/tag/v3.6.0+202404
[3.6.0+202407]: https://github.com/catie-aq/zephyr_6tron-manifest/releases/tag/v3.6.0+202407
[3.7.0+202408]: https://github.com/catie-aq/zephyr_6tron-manifest/releases/tag/v3.7.0+202408
[3.7.0+202412]: https://github.com/catie-aq/zephyr_6tron-manifest/releases/tag/v3.7.0+202412
[4.0.0+202502]: https://github.com/catie-aq/zephyr_6tron-manifest/releases/tag/v4.0.0+202502
[4.1.0+202505]: https://github.com/catie-aq/zephyr_6tron-manifest/releases/tag/v4.1.0+202505
[4.2.0+202508]: https://github.com/catie-aq/zephyr_6tron-manifest/releases/tag/v4.2.0+202508
[4.3.0+202511]: https://github.com/catie-aq/zephyr_6tron-manifest/releases/tag/v4.3.0+202511
[4.4.0+202605]: https://github.com/catie-aq/zephyr_6tron-manifest/releases/tag/v4.4.0+202605
[4.4.0+202606]: https://github.com/catie-aq/zephyr_6tron-manifest/releases/tag/v4.4.0+202606
[4.5.0+202611]: https://github.com/catie-aq/zephyr_6tron-manifest/releases/tag/v4.5.0+202611
