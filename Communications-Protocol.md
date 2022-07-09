# Communications Protocol

Created: July 3, 2022 6:15 PM
Last Edited Time: July 7, 2022 9:15 PM
Type: Technical Spec

# Summary

This page provides an in-depth description of the current protocol for client-server interactions in the Free Realms Unity Reconstruction Project.

# Definitions

| Name | Size (bytes) | Encodes | Notes |
| --- | --- | --- | --- |
| Boolean | 1 | Either false or true | True is encoded as 0x01, false as 0x00. |
| Byte | 1 | An integer between -128 and 127 | Signed 8-bit integer, two's complement |
| Unsigned Byte | 1 | An integer between 0 and 255 | Unsigned 8-bit integer |
| Short | 2 | An integer between -32768 and 32767 | Signed 16-bit integer, two's complement |
| Unsigned Short | 2 | An integer between 0 and 65535 | Unsigned 16-bit integer |
| Int | 4 | An integer between -2147483648 and 2147483647 | Signed 32-bit integer, two's complement |
| Long | 8 | An integer between -9223372036854775808 and 9223372036854775807 | Signed 64-bit integer, two's complement |
| Float | 4 | A single-precision 32-bit IEEE 754 floating point number |  |
| Double | 8 | A double-precision 64-bit IEEE 754 floating point number |  |
| String (n) | varies | A sequence of Unicode scalar values | UTF-16 string as defined by C# |
| UUID | 16 | A UUID | Encoded as an unsigned 128-bit integer |
| Optional X | 0 or size of X | A field of type X, or nothing | Whether or not the field is present must be known from the context. |
| Array of X | count times size of X | Zero or more fields of type X | The count must be known from the context. |
| X Enum | size of X | A specific value from a given list | The list of possible values and how each is encoded as an X must be known from the context. An invalid value sent by either side will usually result in the client being disconnected with an error or even crashing. |

# Packet Format

| Field Name | Field Type | Notes |
| --- | --- | --- |
| Packet Type | Unsigned Byte | Denotes the type of packet: refer to  Packet Type |
| Packet ID | Unsigned Byte | Context-dependent. Changes based on Packet Type. |

# Packet Types

| Type ID | Packet Type |
| --- | --- |
| 0x00 | System |
| 0x01 | Status |
| 0x02 | Login |
| 0x03 | Entity Management |
| 0x04 | Movement |
| 0x05 | Abilities |
| 0x06 | Inventory |
| 0x07 | Animation |
| 0x08 | Chat |

# System (0x00)

## Server-directed

## Client-directed

# Status (0x01)

## Server-directed

### Echo request

Used by the client to request an echo reply

| Packet Type | Packet ID | Directed at | Field Name | Field Type | Notes |
| --- | --- | --- | --- | --- | --- |
| 0x01 | 0x00 | Server | Data | long | value to be echoed back by server |

### Echo reply

Used by the server to reply to an echo request

| Packet Type | Packet ID | Directed at | Field Name | Field Type | Notes |
| --- | --- | --- | --- | --- | --- |
| 0x01 | 0x01 | Server | Data | long | value sent in client’s echo request |

### Keep Alive

The server will frequently send a keep-alive, each containing a random long. The client must respond with the same payload. If the client does not respond to the server for over 30 seconds, the server will kick the client. Similarly, if the server sends no keep-alives for over 20 seconds, the client will disconnect from the server. 

| Packet Type | Packet ID | Directed at | Field Name | Field Type | Notes |
| --- | --- | --- | --- | --- | --- |
| 0x01 | 0x02 | Server | Data | long | payload from server’s keep-alive request |

## Client-directed

### Echo request

Used by the server to request an echo reply

| Packet Type | Packet ID | Directed at | Field Name | Field Type | Notes |
| --- | --- | --- | --- | --- | --- |
| 0x01 | 0x00 | Client | Data | long | value to be echoed back by client |

### Echo reply

Used by the client to reply to an echo request

| Packet Type | Packet ID | Directed at | Field Name | Field Type | Notes |
| --- | --- | --- | --- | --- | --- |
| 0x01 | 0x01 | Client | Data | long | value sent in server’s echo request |

### Keep Alive

The server will frequently send a keep-alive, each containing a random long. The client must respond with the same payload. If the client does not respond to the server for over 30 seconds, the server will kick the client. Similarly, if the server sends no keep-alives for over 20 seconds, the client will disconnect from the server. 

| Packet Type | Packet ID | Directed at | Field Name | Field Type | Notes |
| --- | --- | --- | --- | --- | --- |
| 0x01 | 0x02 | Client | Data | long | a random long |

# Login (0x02)

## Server-directed

## Client-directed

# Entity Management (0x03)

## Server-directed

## Client-directed

### Spawn Self

| Packet Type | Packet ID | Directed at | Field Name | Field Type | Notes |
| --- | --- | --- | --- | --- | --- |
| 0x03 | 0x00 | Client | UUID | UUID |  |
|  |  |  | x | double |  |
|  |  |  | y | float |  |
|  |  |  | z | double |  |

### Spawn Entity

| Packet Type | Packet ID | Directed at | Field Name | Field Type | Notes |
| --- | --- | --- | --- | --- | --- |
| 0x03 | 0x01 | Client | UUID | UUID |  |
|  |  |  | x | double |  |
|  |  |  | y | float |  |
|  |  |  | z | double |  |

### Spawn Entities

| Packet Type | Packet ID | Directed at |  | Field Name | Field Type | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 0x03 | 0x02 | Client | Array | UUID | UUID |  |
|  |  |  |  | x | double |  |
|  |  |  |  | y | float |  |
|  |  |  |  | z | double |  |

### Despawn Entity

| Packet Type | Packet ID | Directed at | Field Name | Field Type | Notes |
| --- | --- | --- | --- | --- | --- |
| 0x03 | 0x03 | Client | UUID | UUID |  |

## Server-directed

### Player Movement

| Packet Type | Packet ID | Directed at | Field Name | Field Type | Notes |
| --- | --- | --- | --- | --- | --- |
| 0x04 | 0x00 | Server | qx | float |  |
|  |  |  | qy | float |  |
|  |  |  | qz | float |  |
|  |  |  | qw | float |  |
|  |  |  | move | boolean | true if going forwards, false otherwise |
|  |  |  | tick | long |  |

## Client-directed

### Player Position

| Packet Type | Packet ID | Directed at | Field Name | Field Type | Notes |
| --- | --- | --- | --- | --- | --- |
| 0x04 | 0x00 | Client | x | float |  |
|  |  |  | y | float |  |
|  |  |  | z | float |  |
|  |  |  | qx | float | quaternion x |
|  |  |  | qy | float | quaternion y |
|  |  |  | qz | float | quaternion z |
|  |  |  | qw | float | quaternion w |
|  |  |  | tick | long |  |

### Entity Position

| Packet Type | Packet ID | Directed at | Field Name | Field Type | Notes |
| --- | --- | --- | --- | --- | --- |
| 0x04 | 0x01 | Client | UUID | UUID |  |
|  |  |  | x | float |  |
|  |  |  | y | float |  |
|  |  |  | z | float |  |
|  |  |  | qx | float | quaternion x |
|  |  |  | qy | float | quaternion y |
|  |  |  | qz | float | quaternion z |
|  |  |  | qw | float | quaternion w |

# Abilities (0x05)

## Server-directed

## Client-directed

# Inventory (0x06)

## Server-directed

## Client-directed

# Animation (0x07)

## Server-directed

## Client-directed

# Chat (0x08)

## Server-directed

## Client-directed