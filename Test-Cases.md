# Message Parsing/Handling Test Cases

* Convert message(s) to JSON
* Convert message(s) from JSON
* Error on schema violation

# Client Test Cases

## Connection

* Successful connect to server
* Server disconnect during handshake/RequestServerInfo

## Device Handling

* Device connect (send event to owner)
* Device disconnect (send event to owner)
* Send fully updated device list on RequestDeviceList
* Device scanning finished (send event to owner)
* Error on incorrect device index in device command (?)
* Error on incorrect device attributes in generic device command (?)
* Error on message that violates schema check

## Logging

* Send log messages on RequestLogMessage
* Only send log messages up to level set by RequestLogMessage

# Server Test Cases

## Device Handling

* Device connect (send event to client)
* Device disconnect (send event to client)

## Message Handling

* Message downgrading to older client version

# Websocket Server Test Cases