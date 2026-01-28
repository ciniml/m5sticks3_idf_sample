# M5StickS3 ESP-IDF Sample

ESP-IDF 5.4.2 + M5Unified sample project for M5StickS3.

## Features

- LCD display using M5Unified
- Display "Hello World!" on the screen

## Requirements

- ESP-IDF v5.4.2
- M5StickS3

## Build Instructions

```bash
# Activate ESP-IDF environment
source ~/esp-idf/5.4.2/export.sh

# Set target (first time only)
idf.py set-target esp32s3

# Build
idf.py build

# Flash and monitor
idf.py -p /dev/ttyACM0 flash monitor
```

## Dependencies

- [M5Unified](https://github.com/m5stack/M5Unified) v0.2.13
- [M5GFX](https://github.com/m5stack/M5GFX) v0.2.19

## License

This project is licensed under [CC0 1.0 Universal](LICENSE).
