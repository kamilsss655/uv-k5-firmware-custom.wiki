## NUNU Protocol

This firmware incorporates message hopping mesh network functionality called the **"NUNU Protocol"**.

Which allows to extend the range of infrastructure-less communications via intermediate stations (nodes).

This way of communications can also be described as [flooding](https://en.wikipedia.org/wiki/Flooding_(computer_networking)).

The protocol is based on the [Meshtastic principles](https://meshtastic.org/docs/overview/mesh-algo).

For a quick explanation of Meshtastic please check out video below:

[![Meshtastic algorithm](https://img.youtube.com/vi/7v6UbC5blJU/0.jpg)](https://www.youtube.com/watch?v=7v6UbC5blJU)

## Functionalities

todo

## Packet structure

Packet structure:
| Size | Name | Description |
| --- | --- | --- |
| uint8_t[4] | sync word | Sync word for this FW `0x30 0x72 0x57 0x6C` |
| uint8_t | header | Packet header |
| uint8_t[30] | payload | Packet payload (can be encrypted) |
| unsigned char[13] | nonce | Packet nonce used for encryption |

Header types:
| Value | Name | Description |
| --- | --- | --- |
| 100 | MESSAGE_PACKET | Unencrypted message |
| 101 | ENCRYPTED_MESSAGE_PACKET | Encrypted message |
| 102 | ACK_PACKET | ACK message |
| 103 | INVALID_PACKET | Invalid packet, headers greater and equal to this one as treated as invalid packets |

To achieve reverse compatibility with other firmwares headers below `100` are treated as `MESSAGE_PACKET`.