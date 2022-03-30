# [Wiki Homepage](https://github.com/brennanyama/LoRaCommunicationProtocol/wiki)

The purpose of this repository is to document a standardized communication protocol over LoRa radio for robot communication. When sending data over a bandwith-limited wireless connection, it is important to minimize redundant information. A standardized communication protocol describes the information contained in each byte of a data packet, which reduces the need for redundant information like deliminating bytes and human-readable exposition.

Notes:
* This protocol defines a _packet_ as a block of data (in bytes) sent across a network and an _epoch_ as a block of data greater than a single packet, requiring that the block of data be broken into multiple packets and sent separately.
* If you see a number, assume that it is described as a base10 integer. If used, binary numbers will be preceeded with `b` and hexidecimal numbers will be preceeded with `0x`. e.g. `30` = `b11110` = `0x1E`.

## Packet types

* [00_pingRequest](): Request ping. (msgId, nodeId)
* [01_pingConfirm](): Confirm receipt of requested ping. (msgId, nodeId, recRssi)
* [02_pingRequestStamped](): Request ping with timestamp. (msgId, nodeId, hh, mm, ss, ms)
* [03_pingConfirmStamped](): Confirm receipt of requested ping with timestamp. (msgId, nodeId, recRssi, hh, mm, ss, ms)
* [04_enableRequest](): Request enable. (msgId, nodeId, enabled)
* [05_enableConfirm](): Confirm receipt of requested enable. (msgId, nodeId, recRssi, enabled)
* [06_enableRequestStamped](): Request enable with timestamp. (msgId, nodeId, hh, mm, ss, ms, enabled)
* [07_enableConfirmStamped](): Confirm receipt of requested enable with timestamp. (msgId, nodeId, recRssi, hh, mm, ss, ms, enabled)

* [08_controlRequest2ch](): Request control using 2 channels. (msgId, nodeId, enabled, ch0, ch1)
* [09_controlConfirm2ch](): Confirm receipt of requested control using 2 channels. (msgId, nodeId, recRssi, enabled)
* [10_controlRequest2chStamped](): Request control using 2 channels with timestamp. (msgId, nodeId, hh, mm, ss, ms, enabled, ch0, ch1)
* [11_controlConfirm2chStamped](): Confirm receipt of requested control using 2 channels with timestamp. (msgId, nodeId, hh, mm, ss, ms, recRssi, enabled)
* [12_controlRequest2ch](): Request control using 2 channels. (msgId, nodeId, enabled, ch0, ch1)
* [13_controlConfirm2ch](): Confirm receipt of requested control using 2 channels. (msgId, nodeId, recRssi, enabled)
* [14_controlRequest2chStamped](): Request control using 2 channels with timestamp. (msgId, nodeId, hh, mm, ss, ms, enabled, ch0, ch1)
* [15_controlConfirm2chStamped](): Confirm receipt of requested control using 2 channels with timestamp. (msgId, nodeId, hh, mm, ss, ms, recRssi, enabled)



