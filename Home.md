# [Wiki Homepage](https://github.com/brennanyama/LoRaCommunicationProtocol/wiki)

The purpose of this repository is to document a standardized communication protocol over LoRa radio for robot communication. When sending data over a bandwith-limited wireless connection, it is important to minimize redundant information. A standardized communication protocol describes the information contained in each byte of a data packet, which reduces the need for redundant information like deliminating bytes and human-readable exposition.

This communication protocol strictly defines two words:
* Packet: A block of data (in bytes) sent across a network. This communication protocol does not explicitly mandate a packet size.
* Epoch: When it is necessary to transmit a block of data that exceeds the number of bytes than a single packet, break the block of data into multiple packets and send them separately. We refer to this whole block of data as an epoch. 

An epoch containing 

## 

`01`
`01`
`01`
`01`

