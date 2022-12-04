# Module `network.serializers`

## Description

This module describes the serializer contract used by the network channel
classes.

A serializer implementation converts between message objects and byte streams
represented by [Serializer.DataStream](serializer.data-stream#SerializerDataStream). The same contract is used by
[Network.Channel](network.channel#NetworkChannel), [Network.AsyncChannel](network.channel#NetworkAsyncChannel), and [Network.EventChannel](network.channel#NetworkEventChannel).

The core synchronous interface consists of the following methods:

- `appendMessage` to queue a message in the serializer buffer.
- `nextMessage` and `containsMessage` to decode and inspect complete messages.
- `read`, `write`, and `accept` to exchange data with an underlying socket or accepted peer.

For coroutine-based code, a second implementation may also provide async variants. The methods suspend until more data
becomes available or a connection is accepted, and they are used by [Network.AsyncChannel](network.channel#NetworkAsyncChannel). Event-driven code typically
relies on the synchronous interface together with the channel layer's readiness handling.

## Packages

* [[Network|Package Network]]

## Classes

* [Network.AsyncDataSerializer](network.serializers.data#NetworkAsyncDataSerializer)
* [Network.AsyncDatagramSerializer](network.serializers.datagram#NetworkAsyncDatagramSerializer)
* [Network.AsyncServerSerializer](network.serializers.server#NetworkAsyncServerSerializer)
* [Network.AsyncTextSerializer](network.serializers.text#NetworkAsyncTextSerializer)
* [Network.DataSerializer](network.serializers.data#NetworkDataSerializer)
* [Network.Datagram](network.serializers.datagram#NetworkDatagram)
* [Network.DatagramSerializer](network.serializers.datagram#NetworkDatagramSerializer)
* [Network.ServerSerializer](network.serializers.server#NetworkServerSerializer)
* [Network.TextSerializer](network.serializers.text#NetworkTextSerializer)

