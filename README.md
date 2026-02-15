# BatteryNext

A tiny Windows tray utility for Razer Viper V3 Pro battery monitoring.

BatteryNext gives you a simple number in your tray icon. It's written in Rust, uses almost no resources, and doesn't phone home.

## Features

- **Lightweight**: ~350KB executable + hidapi.dll.
- **Visual**: The tray icon *is* the battery percentage. 💯 at full charge, `~` while polling, `??` if device is missing.
- **Zero Config**: Just run it. Right-click for poll interval (1/5/10/30 min), autostart toggle, and manual refresh.
- **Clean**: No installers, no services, no accounts.
- **Resilient**: Handles sleep/wake, session lock/unlock, device reconnection.

## Usage

1. Download `BatteryNext.exe` and `hidapi.dll`.
2. Put both in the same folder. Run it.
3. That's it.

## Compatibility

- **Razer Viper V3 Pro** (Wireless Dongle)
- Other Razer mice with the same protocol not tested, but should work.

## Acknowledgements

Uses [hidapi](https://github.com/libusb/hidapi) for HID device communication.

## License

Apache License 2.0
