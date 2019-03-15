Microsoft Band exposes six Bluetooth services.
- Cargo Service, Cargo Service 2, Cargo Service 3, Cargo Service 4 - used for sending commands to the Band,
- Push Service - used by Band to send events, such as new sensor values, button clicks etc.
- AVRCP

## sdptool output
```
[root@Sailfish nemo]# sdptool records [redacted]
Service Name: Cargo Service
Service RecHandle: 0x10007
Service Class ID List:
  UUID 128: a502ca97-2ba5-413c-a4e0-13804e47b38f
Protocol Descriptor List:
  "L2CAP" (0x0100)
  "RFCOMM" (0x0003)
    Channel: 4
Language Base Attr List:
  code_ISO639: 0x656e
  encoding:    0x6a
  base_offset: 0x100

Service Name: Cargo Service 2
Service RecHandle: 0x10008
Service Class ID List:
  UUID 128: a502ca99-2ba5-413c-a4e0-13804e47b38f
Protocol Descriptor List:
  "L2CAP" (0x0100)
  "RFCOMM" (0x0003)
    Channel: 6
Language Base Attr List:
  code_ISO639: 0x656e
  encoding:    0x6a
  base_offset: 0x100

Service Name: Cargo Service 3
Service RecHandle: 0x10009
Service Class ID List:
  UUID 128: a502ca9a-2ba5-413c-a4e0-13804e47b38f
Protocol Descriptor List:
  "L2CAP" (0x0100)
  "RFCOMM" (0x0003)
    Channel: 7
Language Base Attr List:
  code_ISO639: 0x656e
  encoding:    0x6a
  base_offset: 0x100

Service Name: Cargo Service 4
Service RecHandle: 0x1000a
Service Class ID List:
  UUID 128: a502ca9b-2ba5-413c-a4e0-13804e47b38f
Protocol Descriptor List:
  "L2CAP" (0x0100)
  "RFCOMM" (0x0003)
    Channel: 8
Language Base Attr List:
  code_ISO639: 0x656e
  encoding:    0x6a
  base_offset: 0x100

Service Name: Push Service
Service RecHandle: 0x1000b
Service Class ID List:
  UUID 128: c742e1a2-6320-5abc-9643-d206c677e580
Protocol Descriptor List:
  "L2CAP" (0x0100)
  "RFCOMM" (0x0003)
    Channel: 5
Language Base Attr List:
  code_ISO639: 0x656e
  encoding:    0x6a
  base_offset: 0x100

Service RecHandle: 0x1000c
Service Class ID List:
  "PnP Information" (0x1200)

Service Name: Remote Control
Service Provider: Microsoft
Service RecHandle: 0x1000d
Service Class ID List:
  "AV Remote" (0x110e)
  "AV Remote Controller" (0x110f)
Protocol Descriptor List:
  "L2CAP" (0x0100)
    PSM: 23
  "AVCTP" (0x0017)
    uint16: 0x0103
Profile Descriptor List:
  "AV Remote" (0x110e)
    Version: 0x0104
```