# Bit fields
Bit fields allow you to store "flags" in the form of bytes, inside of another byte. This system is used for constructing a very compact list of channels, but can also be used for other ByteProviders.

## Class
`com.minecade.deepend.bits.BitField.class`

## How to use it
```java
// This is a bitfield object
// that will use com.minecade.deepend.channels.Channel's
BitField<Channel> bitField;
// This is how it's supposed to be initialized.
// You pass is the ByteProviders, that will then
// be used in this bit field
bitField = new BitField<>(Channel.values());
// This will construct an integer containing
// two channels: AUTHENTICATE and ADD_DATA
int i = bitField.construct(Channel.AUTHENTICATE, Channel.ADD_DATA)); // i => 5
// We'll now extract the channels from the integer
Collection<Channel> extracted = bitField.extract(i);
```