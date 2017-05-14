# Message Types

## Unicast

Message targets a single node. Used for configuration.

## Multicast

Message targets a group. Used for control messages.

## Broadcast

Message targets all nodes. Used for informational messages.

# Commands

Messages can carry command + max 7 bytes of payload

| Command | Length (bytes) | Purpose                                 |
|---------|----------------|-----------------------------------------|
| 0x21    | 0              | Node has booted                         |
| 0x40    | 0              | Request state                           |
| 0x50    | 0              | 0 Bit Message (e.g. S0-Sensor)          |
| 0x51    | 1              | 1 Bit Message (e.g. on/off)             |
| 0x52    | 1              | percent Message (e.g. dimmer,position)  |
| 0x70    | 0              | PING                                    |
| 0x71    | 0              | PONG                                    |
| 0x80    | 2              | READ_CONFIG                             |
| 0x81    | 3              | WRITE_CONFIG                            |
| 0x82    | 2              | REIDENT                                 |
| 0xA0    | 2              | Temperature                             |
| 0xA1    | 1              | Humidity                                |
| 0xA2    | 2              | Pressure                                |
| 0xA5    | 2              | Voltage                                 |
| 0xA6    | 2              | Current                                 |
| 0xA7    | 2              | Power                                   |
| 0xB0    | 1              | Generic % (Light-Level, etc)            |