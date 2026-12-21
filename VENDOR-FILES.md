# Vendor files (not included)

The stock firmware image is not redistributed here. Take it from a Nova (`/vendor/firmware/mcuapp_firmware.bin` on the stock Android install) or from the LineageOS vendor files, and check the SHA-256 so you know it is the one decompiled.

```
curl -fL -o mcuapp_firmware.bin https://raw.githubusercontent.com/TheMuppets/proprietary_vendor_retroidpocket_RPN/lineage-24.0/proprietary/vendor/firmware/mcuapp_firmware.bin
```

```
8a66cd6298b67e1732a1bdb11903a15d566d8bb628a74cab5651587e4fde3652  mcuapp_firmware.bin (18704 bytes, V02.11.001.01)
```

The build compares against it at `/opt/nova-mcu-answer-key/mcuapp_firmware.bin`, root-owned and read-only, so the sources cannot be fitted to a writable copy.
