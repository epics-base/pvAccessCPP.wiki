# pvAccess Protocol Specification

## EPICS v4 Working Group

This document was converted from the
[Public Working Draft, 16-October-2015](https://github.com/epics-base/pvDataWWW/blob/ca3848712682132d67b63c7be0fc63e5b0256f6c/mainPage/pvAccess_Protocol_Specification.html),
http://epics-pvdata.sourceforge.net/pvAccess_Protocol_Specification.html
and continues to be updated.

  - Editors:  
    Matej Sekoranja, Cosylab
    Marty Kraimer, BNL
    Greg White, SLAC, PSI
    Andrew Johnson, APS (Invited Expert)
    Benjamin Franksen, HZB (Invited Expert)
    Michael Abbott, DLS (Invited Expert)
    Philip Duval, DESY (Invited Expert)

-----

</div>

## Abstract

This document defines the EPICS communication protocol called
"pvAccess". pvAccess is a high-performance network communication
protocol for signal monitoring and scientific data services
interconnect. It also encompasses a structured data encoding
referred to as "pvData".

The connection setup requirements and individual message constructs of
pvAccess are described. It is intended that sufficient detail is given
for a reader to create an interoperable pvAccess implementation.

EPICS is a computer platform for building the control systems of large
scientific instruments. For more information about EPICS, please refer
to the home page of the [Experimental Physics and Industrial Control
System.](http://www.aps.anl.gov/epics/)

## Status of this Document

Missing aspects of this specification are described in the [last
section](#missing) at the end of this document. It is expected that the
next draft will address these remaining items as a Last Call draft, and
be followed by publication of the specification.

The present implementation of pvAccess largely reflects the
specification as written here. Another document will soon be written to
track the status of the reference implementation with respect to the
specification, showing what has yet to be implemented.

The terms MUST, MUST NOT, SHOULD, SHOULD NOT, REQUIRED, and MAY when
highlighted (through style sheets, and in uppercase in the source) are
used in accordance with [RFC 2119](http://www.ietf.org/rfc/rfc2119.txt)
\[[RFC2119](refs.html#ref-RFC2119)\]. The term NOT REQUIRED (not defined
in RFC 2119) indicates exemption.

In general the text in this document is intended to be
"[normative](http://epics-pvdata.sourceforge.net/charter.html#glossary)",
which is to say it constitutes a formal specification of protocol
itself. As such that text is concise, algorithmic, and describes the
protocol systematically. Such text is in the default font of the
document. The functional consequences of the specification so described,
although not normative, may be important. Such non-normative text is in
*italics*.

## Protocol Versions

This section describes protocol variations based on negotiated version.
The remote peer should be assumed to be Version 1 until the first message is received and decoded.
After this point, the negotiated version is the lesser of the local and peer versions.

As a special exception, a TCP peer must be disconnected if it does not send a valid message within '$EPICS_PVA_CONN_TMO' seconds.

### Version 2

 * v2 server's 'Echo' reply must include the request payload.
 * v2 peers must close TCP connections when no data has been received in '$EPICS_PVA_CONN_TMO' seconds (default 30 sec.).
 * v2 clients must send 'Echo' more often than '$EPICS_PVA_CONN_TMO' seconds.  The recommended interval is half of '$EPICS_PVA_CONN_TMO' (default 15 sec.).

### Version 1
 * v1 servers reply to 'Echo' with empty payload.
 * v1 clients never send 'Echo'.
 * v1 peers never timeout inactive TCP connections.

### Version 0
 * Obsolete version code used by early clients/servers.  Messages are not compatible with >=v1.

## Table of Contents

<div class="toc">

1.  [Overview](#overview)
2.  [Data Encoding](Protocol-Encoding)
3.  [Connection Management](#connection-management)
4.  [Channel Life-cycle](#channel-life-cycle)
5.  [Channel Request Life-cycle](#channel-request-life-cycle)
6.  [Flow Control](#flow-control)
    1.  [Flow Control Example](#flow-control-example)
7.  [Channel Discovery](#channel-discovery)
8.  [Communication Example](#communication-example)
9.  [Protocol Messages](#protocol-messages)
    1.  [Message header](#message-header)
10. [Application Messages](#application-messages)
    1.  [Beacon (0x00)](#beacon-0x00)
    2.  [Connection validation
        (0x01)](#connection-validation-0x01)
    3.  [Echo (0x02)](#echo-0x02)
    4.  [Search request
        (0x03)](#search-request-0x03)
    5.  [Search response
        (0x04)](#search-response-0x04)
    6.  [Create channel
        (0x07)](#create-channel-0x07)
    7.  [Destroy channel
        (0x08)](#destroy-channel-0x08)
    8.  [Channel get
        (0x0A)](#channel-get-0x0a)
    9.  [Channel put
        (0x0B)](#channel-put-0x0b)
    10. [Channel put-get
        (0x0C)](#channel-put-get-0x0c)
    11. [Channel monitor
        (0x0D)](#channel-monitor-0x0d)
    12. [Channel array
        (0x0E)](#channel-array-0x0e)
    13. [Destroy request
        (0xF)](#destroy-request-0xf)
    14. [Channel process
        (0x10)](#channel-process-0x10)
    15. [Get channel type introspection data
        (0x11)](#get-channel-type-introspection-data-0x11)
    16. [Message (0x12)](#protocolMessages:applicationMessages:message)
    17. [Channel RPC
        (0x14)](#channel-rpc-0x14)
    18. [Cancel request
        (0x15)](#protocolMessages:applicationMessages:cancelRequest)
    19. [Origin Tag
        (0x16)](#origin-tag-0x16)
11. [Control Messages](#controlMessages)
    1.  [Mark Total Byte Sent
        (0x00)](#protocolMessages:controlMessages:mark)
    2.  [Acknowledge Total Bytes Received
        (0x01)](#protocolMessages:controlMessages:ackMark)
    3.  [Set byte order
        (0x02)](#protocolMessages:controlMessages:endianess)
    4.  [Echo request
        (0x03)](#protocolMessages:controlMessages:echoRequest)
    5.  [Echo response
        (0x04)](#protocolMessages:controlMessages:echoResponse)
12. [Future Protocol Changes/Updates](#futureProtocolChanges)
13. [Missing Aspects](#missing)

</div>

-----

<div id="contents" class="contents">

## Overview

pvAccess is a high-performance network communication protocol. It is
designed for efficient signal monitoring and the data
requirements of a service oriented architecture.

pvAccess is a successor of [EPICS](http://www.aps.anl.gov/epics/)
Channel Access [bib:caref](#bib:caref).

TCP/IP is used for data transmission. UDP/IP is normally used for
discovery, although discovery over TCP/IP is also allowed. The discovery
mechanism allows the use of other implementations (e.g. UDP/IP for data
transmission).

Port number 5076 is used for UDP traffic by default.
Port number 5075 is preferred for TCP connections, but a random port can be used.

To support multiple local sockets at port 5076 to able all to receive
unicast messages over the UDP a multicast group on local network
interface at address 224.0.0.128, port 5076, is used. Any UDP message
flagged as unicast received at port 5076 MUST be forwarded to the
multicast group with unicast flag cleared.

The pvAccess protocol definition consists of three major parts:

  - A set of data encoding rules that determine how the various data
    types are encoded and deserialized
  - A set of rules that determine how client and server agree on a
    particular encoding
  - A number of message types, that define the interchange between
    endpoints, together with rules which specify what message is to be
    sent under what circumstances.

[Data Encoding](Protocol-Encoding)

## Connection Management

pvAccess uses the concept of a "channel" to denote a connection to a
single named resource that resides on some server. Channels are
subordinate to the TCP connection between a client and server: a channel
can only be created if a TCP connection has already been established;
likewise, if the TCP connection is terminated, then all subordinate
channels are implicitly destroyed.

Each TCP connection has associated Quality of Service (QoS) parameters.
Regardless of how many channels are handled by either client or server,
each client and server pair MUST be connected with exactly one TCP
connection for each QoS parameter value.

When establishing a TCP connection, a simple handshake MUST be
performed. The client opens a TCP connection to the server and waits
until the Connection Validation message is received. The server MUST
initially send a Set byte order control message to notify the client
about the byte order to be used for this TCP connection. After that the
server MUST send the Connection Validation message. If the client
correctly decodes messages it MUST respond with a Connection Validation
response message. Now the connection is verified and the client may
start sending requests. The client SHOULD keep the connection
established until the last active channel gets destroyed. However, to
optimize resource reallocation it MAY delay connection destruction.

Both parties MUST constantly monitor whether the connection is valid and
not simply rely on TCP mechanisms. pvAccess achieves this by sending
some small amount of data with a minimum period. If there is no send
operation otherwise called within a predetermined period of time (SHOULD
be 15 seconds), an echo message MUST be sent. In case of connection
failure, TCP will report a connection loss on send. If there is no
response in a predetermined period of time, the connection SHOULD be
marked as unresponsive. An echo message MUST be periodically sent until
a response is received or the connection is reported to be lost. If an
echo response is received and transport is marked as unresponsive, then
transport SHOUD be reported to be responsive.

![Connection State Diagram](img/pvAccessSpec_ConnectionStates.png)

Connection State Diagram.

When connection is terminated all related resources MUST be freed. On
the server side all channels including their requests MUST be destroyed
(this includes all *serverChannelID*s). On the client side all channels
and their requests MUST be put to disconnected state and searching for
channels initiated. *clientChannelID*s and *requestID*s SHOULD be
retained until channel or request are destroyed on client side. Once IDs
are freed they MAY be recycled - used for other channels/requests in the
future.

When disconnected client channels are found on the network and
connection is re-established, channels are put back to connected state
and all their requests re-initialized; in addition, monitors are
re-started.

## Channel Life-cycle

![Channel State Diagram](img/pvAccessSpec_ChannelStates.png)

Channel State Diagram.

When a channel is instantiated by a client application, its state MUST
be set to a NEVER\_CONNECTED state. This indicates that the channel is
currently being connected for the first time. The connection proccess
within the client MUST repetedly attempt to find a server hosting the
channel by broadcasting or multicasting channel search requests. When a
server response is received, the client MUST connect to the server
responding to the search request using the protocol and address data
from the search request response. If a connection has already been
established by the client, it MUST be reused. A client API MAY also
allow a user-specified server address; in this case, the searching
process would be bypassed and the specified server address data used
directly.

When a connection is established and verified, a channel create request
message MUST be sent by the server. When the client receives a channel
create response message with a success status, it MUST set the channel
to the CONNECTED state.

A channel MUST be in a CONNECTED state to be able to accept channel
related requests.

When the connection is lost, the channel state MUST be set to
DISCONNECTED. In this state, clients MUST start the connection process
as described above. On reconnect, the channel's state MUST be set back
to CONNECTED.

A channel MAY be destroyed any time (in any state) and then its state
MUST be set to DESTROYED. Once the channel is destroyed, it MUST NOT be
used anymore.

## Channel Request Life-cycle

![Channel Request State Diagram](img/pvAccessSpec_RequestStates.png)

Channel Request State Diagram.

Channel requests (get, put, get-put, RPC, process) have a state. When
instantiated, they MUST be set to the INIT state. A specific per request
initialization message MUST be sent to the server. The request MUST NOT
be used until a successful initialization response is received from the
server and put to the READY state. If initialization fails, the client
MUST be notified about the failure and the request put to the DESTROYED
state.

Actual actions, e.g. get, MAY only be invoked when a request is in the
READY state. When one action is in progress, the request is put into the
REQUEST\_IN\_PROGRESS state and set back to the READY state when the
action is completed. This implies that actions MUST NOT be run in
parallel.

When a connection is lost, a request MUST be put into the DISCONNECTED
state and automatically reinitialized when the connection is
reestablished (as if the request were newly instantiated).

A pending request MAY be canceled. Actual cancellation MAY be ignored,
however completion of the request MUST be always reported via request
completion callback mechanism.

A request MAY be destroyed at any time (in any state) and then its state
MUST be set to DESTROYED. Once the request is destroyed, it MUST NOT be
used anymore.

## Flow Control

This section is **not** intended to be
[normative](http://epics-pvdata.sourceforge.net/charter.html#normative).
It is given only to help developers write agents that implement pvAccess
optimally with respect to monitoring. This section does not describe the
protocol itself.

A pvAccess implementation SHOULD implement flow control such that each
endpoint should try to send as much monitoring data as it can subject to
an upper limit calculated with respect to the amount of the other
party's free receive buffer size. Were this limit to be reached,
monitors would start piling up in the monitors' circular buffer queues.

Usually flow control algorithms wait for congestion to occur before they
are triggered. They are causal. However, due to the isolated nature of
TCP connection - there are always only two parties involved - it is
possible to predict congestions using the following algorithm:

  - Both parties exchange their receive socket and local buffer sizes
  - Periodically, i.e. every N bytes, they send a control message
    marking the total number of bytes sent to the other party
  - When the other party receives the control message it responds with a
    complementary control message indicating the received marker value.
    This acknowledges the reception of total bytes sent
  - The difference between the total bytes sent and the last
    acknowledged marker received gives an indication of how full the
    other party's receive buffers are. This number should never exceed
    the total sum of receive buffer sizes.

Flow control is needed only to optimize subscription messages back to
the client (i.e. monitors). For other messages TCP flow control is
sufficient.

A pvAccess implementation SHOULD implement flow control such that each
endpoint should try to send as much monitoring data as it can subject to
an upper limit calculated with respect to the amount of the other
party's free receive buffer size. Were this limit to be reached,
monitors would start piling up in the monitors' circular buffer queues.

### Flow Control Example

The intention of flow control is to avoid having the following behavior,
which typically results from pure TCP flow control:

  - Let's assume the client's Rx buffers are full.
  - The server sends monitors until TCP detects the client's Rx buffer
    is full.
  - After some time the client's Rx buffer is immediately emptied. This
    is a consequence of the fact that bulk reads are made from the
    socket rather than reading message by message (because OS calls are
    expensive).
  - Server starts sending monitors until all the buffers are full (the
    server will fill all the buffers before the client actually
    processed received monitors\!).

Such situations as described above would result in monitors like the
following (identified by their sequential
    number):

    0 1 2 3 4 (buffers full) 7 8 9 10 11 12 (buffers full) 22 23 24 25 26 27 28 (buffers full)

Flow control can make this
    better:

    0 1 2 3 4 (buffers full) 7 8 (buffers still full, but for less time since the server would send only as much as the client can handle) 10 11 (...) 14 15 (...) 18 19

The result is more fluid and up-to-date arrival of monitors, which
overcomes the combined problems of slow processing and large buffers.

Requiring flow control (in addition to already existing monitor queues)
would add complexity to the protocol's implementation. It needs to be
decided whether the above flow control should be specified as part of
the normative specification, or only suggested non-normatively. At
present, it is only suggested.

## Channel Discovery

pvAccess uses a broadcast/multicast channel discovery mechanism using
UDP; search messages are usually sent to broadcast addresses and servers
hosting searched channels respond with a message containing their server
address and port. In addition pvAccess transparently supports multicast,
if an address is a multicast address the implementation SHOULD
transparently handle it. That is, it should join the multicast group in
order to receive multicast messages.

Possible future addition: UDP congestion control should be added to the
specification to prevent the possibility of poor implementations
flooding a network with UDP search messages. Currently a simple and
robust algorithm is used in the reference implementation. The optimality
of the algorithm should to be verified and added to this specification.

## Communication Example

The following table illustrates messages sent between a client and a
server where the client issues a get request on a channel.


|    Server                    |                            | Client                                  |
| ---------------------------- | -------------------------- | --------------------------------------- |
|                              | \<----                     | searchRequest (UDP broadcast/multicast) |
| searchResponse (UDP unicast) | \----\>                    |                                         |
|                              | TCP connection established |                                         |
| setByteOrderControlMessage   | \----\>                    |                                         |
| connectionValidationRequest  | \----\>                    |                                         |
|                              | \<----                     | connectionValidationResponse            |
|                              | \<----                     | createChannelRequest                    |
| createChannelResponse        | \----\>                    |                                         |
|                              | \<----                     | channelGetRequestInit                   |
| channelGetResponseInit       | \----\>                    |                                         |
|                              | \<----                     | channelGetRequest                       |
| channelGetResponse           | \----\>                    |                                         | 
|                              | \<----                     | ...                                     |
| ...                          | \----\>                    |                                         |
|                              | \<----                     | destroyRequest                          |
|                              | \<----                     | channelDestroyRequest                   |
| channelDestroyResponse       | \----\>                    |                                         |

## Protocol Messages

The pvAccess protocol uses two protocol message types:

  - Control messages. These include flow control and have no payload
  - Application messages. These are the requests and their responses.

Each message consists of a message header and, optionally a message
payload that immediately follows the header. Messages MUST BE aligned on
a 64-bit boundary.

Every implementation of the protocol which purports to support this
specification version of the protocol, MUST also support all prior
specification versions of the protocol. Every implementation of the
protocol MUST clearly indicate the most recent specification version to
which it is conformant, using the version URLs above.

### Message Header

Each protocol message has a fixed 8-byte header that MUST be encoded as
if it were expressed by the following structure:

    struct pvAccessHeader {
        byte magic;
        byte version;
        byte flags;
        byte messageCommand;
        int payloadSize;
    };

The semantics of these message header components are given in the
following
table.

|         Member | Description                                             |
| -------------: | ------------------------------------------------------- |
|          magic | pvAccess protocol magic code. This MUST always be 0xCA. |
|        version | Protocol version.                                       |
|          flags | Message flags.                                          |
| messageCommand | Message command (i.e. create, get, put, process, etc.). |
|    payloadSize | Message payload size (non-aligned, in bytes).           |

pvAccess Header Members.


<table>
<tr><th>bit</th><th>Value</th><th>Description</th></tr>
<tr><td rowspan="2">0</td><td>0</td><td>Application message</td></tr>
<tr><td>1</td><td>Control message</td></tr>
<tr><td>1, 2, 3</td><td>0</td><td>Unused, MUST be 0</td></tr>
<tr><td rowspan="4">5, 4</td><td>00</td><td>Not segmented message</td></tr>
<tr><td>01</td><td>First messsage (of set of segmented messages)</td></tr>
<tr><td>10</td><td>Last message (of set of segmented messages)</td></tr>
<tr><td>11</td><td>Middle messsage (of set of segmented messages)</td></tr>
<tr><td rowspan="2">6</td><td>0</td><td>Message sent by client</td></tr>
<tr><td>1</td><td>Message sent by server</td></tr>
<tr><td rowspan="2">7</td><td>0</td><td>Little endian byte order</td></tr>
<tr><td>1</td><td>Big endian byte order</td></tr>
</table>
pvAccess Header Flags Description.

Between two segmented messages of the same set there MUST NOT be any
other application message than the segmented message of the same set.
Control messages are allowed to be in-between.

Alignment offset MUST be preserved between segmented messages, i.e. if
the last sent byte of a segmented message is misaligned by 6 bytes to
the 64-bit aligned start of the message reference point, then the next
segmented message needs to insert 6 padding bytes at the start of the
next segmented message payload.

## Application Messages

This section describes the message payloads for application messages.
Each subsection describes a single message command
(*pvAccessHeader.messageCommand*).

"request" means a message sent by a client, and "response" means a
message sent by a server. <span class="ed priv"> Is this specifically in
response to the client request? If so, as written "response" does not
say that\!</span>

In order to understand specific application messages it is helpful to be
familiar with the EPICS V4
[pvAccess](http://epics-pvdata.sourceforge.net/docbuild/pvAccessJava/tip/documentation/pvAccessJava.html)
Programmers Reference.

Most application messages below relate to the management of process
variable channels. A process variable, or PV, is a dynamical quantity
and its associated local processing semantics, as understood by process
control systems. pvAccess has been designed to specifically integrate
with process control systems, particularly EPICS V4, to provide an
efficient interconnect for systems involved in the exchange of PV
related information. Agent systems connect to a process control computer
(via pvAccess) hosting PVs, by opening a "Channel" to each PV of
interest. A channel is the temporal connection between pvAccess agents,
with respect to one process variable.

All application message MUST be sent over the data transmission
transport unless explicitly specified. TCP/IP is the transport in the
reference implementation. A response message MUST be sent over the same
transport as that on which the request was received.

### Beacon (0x00)

Servers MUST broadcast or multicast beacons over UDP. Beacons are be
used to announce new servers and server restarts.

    struct beaconMessage {
        byte[12] guid;
        byte flags;
        byte beaconSequenceId;
        short changeCount;
        byte[16] serverAddress;
        short serverPort;
        string protocol;
        FieldDesc serverStatusIF;
        [if serverStatusIF != NULL_TYPE_CODE] PVField serverStatus;
    };

|            Member | Description                                                                                       |
| ----------------: | ------------------------------------------------------------------------------------------------- |
|              guid | Server GUID (Globally Unique Identifier). MUST change every restart.                              |
|             flags | reserved                                                                                          |
|  beaconSequenceId | Beacon sequence ID (counter w/ rollover). Can be used to detect UDP routing problems.             |
|       changeCount | Count (w/ rollover) that changes every time server's list of channels changes.                    |
| serverAddressIPv6 | Server address (e.g. for IP transports IPv6 or IPv6 encoded IPv4 address).                        |
|        serverPort | Server port (e.g. for IP transport socket port where server is listening).                        |
|          protocol | Protocol/transport name (e.g. "tcp" for standard pvAccess TCP/IP communication).                  |
|    serverStatusIF | Optional server status Field description, NULL\_TYPE\_CODE MUST be used indicate absence of data. |
|      serverStatus | Optional server data.                                                                             |

Beacon Message Members.

When a pvAccess server is started it MUST start emitting beacons.
Clients MUST monitor all beacons. A beacon received from an as yet
unknown serverAddress:serverPort MUST be interpreted as indicating that
a new server has come online. A beacon with the same
serverAdddress:serverPort address as one already received but has
different globally unique ID (guid), MUST be interpreted as indicating
that the server was restarted. In both cases a client SHOULD boost
searching of not yet found channels. A client SHOUD also boost searching
of not yet found channels when changeCount changes (this indicates that
the server might host new channels). A client MAY disconnect old
connections or wait until connection loss is detected (on failed Echo
message send).

Each server transport instance SHOULD emit its own beacons. For example,
if a server supports data transmission over TCP/IP and UDP/IP then these
SHOULD both emit beacons. If the instances are tightly coupled, i.e.
they have the same lifecycle and share the same channels, then only one
server MAY emit beacons.

Due to the fact that UDP does not guarantee delivery, a server MUST send
several beacons to notify that it is alive (e.g. 15 beacons with 1Hz
period). After a longer period it MAY stop sending them, however it is
recommended that it SHOULD continue merely with a low rate (e.g. one
beacon per minute) to report serverStatus.

Beacons SHOULD not be used to report connection-valid status.

### Connection validation (0x01)

A "connection validation" message MUST be the first application message
sent from the server to a client when a TCP/IP connection is
established. The message indicates that the server is ready to receive
requests. The client MUST NOT send any messages on the connection until
it has received a connection validation message from the server.

The purpose of the connection validation message is two-fold:

  - It informs the client of the connection and protocol details.
  - It prevents the client from writing a request message to its local
    transport buffers until after the server has acknowledged that it
    can actually process the request. This avoids a race condition
    caused by the server's TCP/IP stack accepting connections in its
    backlog while the server is in the process of shutting down. If the
    client were to send a request in this situation, the request would
    be lost but the client could not safely reissue the request because
    that might violate at-most-once semantics.

The connection validation message guarantees that a server is not in the
middle of shutting down when the server's TCP/IP stack accepts an
incoming connection, and so avoids the race condition.

The connection validation request and connection validation response
messages are defined as follows:

    struct connectionValidationRequest {
        int serverReceiveBufferSize;
        short serverIntrospectionRegistryMaxSize;
        string[] authNZ;                        // list of supported authNZ;
    };
    
    // TODO new message code (from server) 0x09
    struct connectionValidated {
        Status status;
    };
    
    // TODO new message code 0x05
    struct authNZRequest {
        FieldDesc dataIF;
        [if dataIF != NULL_TYPE_CODE] PVField data;
    };
    
    struct authNZResponse {
        FieldDesc dataIF;
        [if dataIF != NULL_TYPE_CODE] PVField data;
    };
    
    // TODO new message code (from server) 0x06
    struct aclChange {
        int clientChannelID;
        struct {
            int requestID;  // invalid ID is 0 (means for channel)
            BitSet[] rights;   // get has only one bit-set (readRights), put-get has 2 (read and write), channel has one (allowed/dissallowed request)
        } changes[];
    };
    
    struct connectionValidationResponse {
        int clientReceiveBufferSize;
        short clientIntrospectionRegistryMaxSize;
        short connectionQos;
        string authNZ;                          // selected authNZ plugin;
        // Optional, content depends on authNZ
        FieldDesc dataIF;  
        PVField data;
    };


In the connectionValidationRequest, the server lists the support authentication methods.
Currently supported are "anonymous" and "ca".
In the connectionValidationResponse, the client selects one of these.
For "anonymous", no further detail is required.
For "ca", a structure with string elements "user" and "host" needs to follow.


|                             Member | Description                                                                |
| ---------------------------------: | -------------------------------------------------------------------------- |
|            serverReceiveBufferSize | Server receive buffer size in bytes.                                       |
|      serverReceiveSocketBufferSize | Server socket buffer size in bytes.                                        |
| serverIntrospectionRegistryMaxSize | Maximum number of introspection registry entries server is able to handle. |
|                             authNZ | List of supported authentication modes                                     |

Connection Validation Request Message
Members.

|                             Member | Description                                                                |
| ---------------------------------: | -------------------------------------------------------------------------- |
|            clientReceiveBufferSize | Client receive buffer size in bytes.                                       |
|      clientReceiveSocketBufferSize | Client socket buffer size in bytes.                                        |
| clientIntrospectionRegistryMaxSize | Maximum number of introspection registry entries client is able to handle. |
|                      connectionQoS | Connection QoS parameters.                                                 |

Connection Validation Response Message Members.

|   bit | Description               |
| ----: | ------------------------- |
|   0-6 | Priority level \[0-100\]. |
|     7 | Unused, MUST be 0.        |
|     8 | Low-latency priority.     |
|     9 | Throughput priority.      |
|    10 | Enable compression.       |
| 11-15 | Unused, MUST be 0.        |

Connection QoS Parameters Description.

Each Quality of Service (QoS) parameter value REQUIRES a separate TCP/IP
connection. If the Low-latency priority bit is set, this indicates
clients should attempt to minimize latency if they have the capacity to
do so. If the Throughput priority bit is set, this indicates a client
similarly should attempt to maximize throughput. How this is achieved is
implementation defined. The Compression bit enables compression for the
connection <span class="ed priv">Which compression? From which support
layer</span>. A matter for a future version of the specification should
be whether a streaming mode algorithm should be specified.

### Echo (0x02)

An Echo diagnostic message is usually sent to check if TCP/IP connection
is still valid.

    struct echoRequest {
        byte[] somePayload;
    };
    
    struct echoResponse {
        byte[] samePayloadAsInRequest;
    };

|      Member | Description                              |
| ----------: | ---------------------------------------- |
| somePayload | Arbitrary payload content, can be empty. |

Echo request message members.

|                 Member | Description                         |
| ---------------------: | ----------------------------------- |
| samePayloadAsInRequest | Same paylaod as in request message. |

Echo response message members.

Version 1 servers do not support the payload and will always send an empty reply.
Version 2 servers return the payload.

### Search request (0x03)

A channel "search request" message SHOULD be sent over UDP/IP, however
UDP congestion control SHOULD be implemented in this case. A server MUST
accept this message also over TCP/IP.

``` 
        
struct searchRequest {
    int searchSequenceID;
    byte flags; // 0-bit for replyRequired, 7-th bit for "sent as unicast" (1)/"sent as broadcast/multicast" (0)

    byte[3] reserved;
    
    // if not provided (or zero), the same transport is used for responses
    // needs to be set when local broadcast (multicast on loop interface) is done
    byte[16] responseAddress; // e.g. IPv6 address in case of IP based transport, UDP
    short responsePort;       // e.g. socket port in case of IP based transport
    
    string[] protocols;
    
    struct {
        int searchInstanceID;
        string channelName;
    } channels[];
};
```

|           Member | Description                                                                             |
| ---------------: | --------------------------------------------------------------------------------------- |
| searchSequenceID | Search sequence ID (counter w/ rollover), can be used by congestion control algorithms. |
|    replyRequired | 0x01 to force server to respond even if it does not host channel(s), 0x00 otherwise.    |
|         protocol | A set of allowed protocols to respond. Unrestricted if array is empty.                  |
| searchInstanceID | ID to be used to associate response with the following channel name.                    |
|      channelName | Non-empty channel name, maximum length of 500 characters.                               |

Search request message members.

Note that the element count for protocol uses the normal size encoding, i.e. unsigned 8-bit integer 1 for one
supported protocol.
The element count for the channels array, however, always uses an unsigned 16 bit integer.
This choice is based on the reference implementations which append channel names to the network buffer and
update the count. With normal size encoding, an increment to 254 would change the count from requiring 1 byte to 3 bytes, shifting already added channel names.

The response to a search request is defined as messageCommand 0x04, see
below.

### Search response (0x04)

A "search response" message MUST be sent as the response to a search
request (0x03) message.

    struct searchResponse {
        byte[12] guid;          
        int searchSequenceID;
        byte[16] serverAddress; // e.g. IPv6 address in case of IP based transport 
        short serverPort;       // e.g. socket port in case of IP based transport
        string protocol;
        boolean found;
        int[] searchInstanceIDs;
    };

|            Member | Description                                                                       |
| ----------------: | --------------------------------------------------------------------------------- |
|  searchSequenceID | Search sequence ID, same as specified in search request.                          |
|             found | Flag indicating whether response contains IDs of found or not found channels.     |
| serverAddressIPv6 | Server address (e.g. in case of IP transport IP or IPv6 encoded IPv4 address).    |
|        serverPort | Server port (e.g. in case of IP trasnport socket port where server is listening). |
|          protocol | Protocol name, "tcp" for standard pvAccess TCP/IP communication.                  |
| searchInstanceIDs | IDs, associated with names in the request, relevant to this response.             |

Search response message members.

A client MUST examine the protocol member field to verify it supports
the given exchange protocol; if not, the search response is ignored.

The count for the number of searchInstanceIDs elements is always sent as an unsigned 16 bit integer,
not using the default size encoding.

### Create channel (0x07)

A channel provides a communication path between a client and a server
hosted "process variable."

Each channel instance MUST be bound only to one connection.

    struct createChannelRequest {
        short count;
        struct {
            int clientChannelID;
            string channelName;
        } channels[];
    };
    
    struct createChannelResponse {
        int clientChannelID;
        int serverChannelID;
        Status status;		
        [if status.type == OK | WARNING] short accessRights;
    };

|          Member | Description                                                                        |
| --------------: | ---------------------------------------------------------------------------------- |
| clientChannelID | Client generated channel ID.                                                       |
|     channelName | Name of the channel to be created, non-empty and maximum length of 500 characters. |

Create channel request message members.


The `createChannelRequest.channels` array starts with a `short` count,
not using the normal size encoding.
Current PVA server implementations only support requests for creating
a single channel, i.e. the `count` must be 1.



|          Member | Description                                     |
| --------------: | ----------------------------------------------- |
| clientChannelID | Client generated channel ID, same as in request |
| serverChannelID | Server generated channel ID.                    |
|          status | Completion status.                              |
|    accessRights | Access rights (TBD).                            |

Create channel response (per channel) message members.

NOTE: A server MUST store the clientChannelID and respond with its value
in a destroyChannelMessage when a channel destroy request is requested,
see below. A client uses the serverChannelID value for all subsequent
requests on the channel. Agents SHOULD NOT make any assumptions about
how given IDs are generated. IDs MUST be unique within a connection and
MAY be recycled after a channel is disconnected.

### Destroy channel (0x08)

A "destroy channel" message is sent to a server to destroy a channel
that was previously created (with a create channel message).

    struct destroyChannelRequest {
        int clientChannelID;
        int serverChannelID;
    };
    
    struct destroyChannelResponse {
        int clientChannelID;
        int serverChannelID;
    };

NOTE: As of May 2019, C++ and Java implementations of PVA server expect and return { SID, CID },
not { CID, SID }. The C++ client on the other hand expects { CID, SID }.
Proposal is to keep the current server implementation, i.e. 

    struct destroyChannelRequest {
        int serverChannelID;
        int clientChannelID;
    };
    
    struct destroyChannelResponse {
        int serverChannelID;
        int clientChannelID;
    };


|          Member | Description                                              |
| --------------: | -------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create response. |
| clientChannelID | Client generated channel ID, same as in create request.  |

Destroy channel
request.

|          Member | Description                                              |
| --------------: | -------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create response. |
| clientChannelID | Client generated channel ID, same as in create request.  |

Destroy channel response.

If the request (clientChannelID, serverChannelID) pair does not match,
the server MUST respond with an error status. The server MAY break its
response into several messages.

NOTE: A server MUST send this message to a client to notify the client
about server-side initiated channel destruction. Subsequently, a client
MUST mark such channels as disconnected. If the client's interest in the
process variable continues, it MUST start sending search request
messages for the channel.  

### Channel get (0x0A)

A "channel get" set of messages are used to retrieve (get) data from the
channel.

    struct channelGetRequestInit {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x08 for INIT;
        FieldDesc pvRequestIF;
        PVField pvRequest;
    };
    
    struct channelGetResponseInit {
        int requestID;
        byte subcommand;
        Status status;
        [if status.type == OK | WARNING] FieldDesc pvStructureIF;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Client generated request ID.                                     |
|      subcommand | 0x08                                                             |
|     pvRequestIF | pvRequest Field description.                                     |
|       pvRequest | pvRequest structure.                                             |

Channel get init request.

|        Member | Description                                     |
| ------------: | ----------------------------------------------- |
|     requestID | Request ID, same as in request message.         |
|    subcommand | 0x08, same as in request message.               |
|        status | Completion status.                              |
| pvStructureIF | pvStructure (data container) Field description. |

Channel get init response.

After a get request is successfully initialized, the client can issue
actual get request(s).

    struct channelGetRequest {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x00 or 0x40 for GET; additional 0x10 mask for DESTROY;
    };
    
    struct channelGetResponse {
        int requestID;
        byte subcommand;
        Status status;
        [if status.type == OK | WARNING] BitSet changedBitSet;
        [if status.type == OK | WARNING] PVField pvStructureData;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Request ID, same as in init message.                             |
|      subcommand | 0x00 for GET, additional 0x10 mask for DESTROY.                  |

Channel get request.

|          Member | Description                             |
| --------------: | --------------------------------------- |
|       requestID | Request ID, same as in request message. |
|      subcommand | Same as in request message.             |
|          status | Completion status.                      |
|   changedBitSet | Changed BitSet for pvStructureData.     |
| pvStructureData | Data structure.                         |

Channel get response.

Most implementations send a 0x00 subcommand to GET data,
but based on the original protocol documentation 0x40
is also in use.

NOTE: if the DESTROY mask is applied, the server MUST destroy the
request after the get response and the client MUST do the same after it
receives the response.

### Channel put (0x0B)

A "channel put" set of messages are used to set (put) data to the
channel.

    struct channelPutRequestInit {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x08;
        FieldDesc pvRequestIF;
        PVField pvRequest;
    };
    
    struct channelPutResponseInit {
        int requestID;
        byte subcommand;
        Status status;
        [if status.type == OK | WARNING] FieldDesc pvPutStructureIF;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Client generated request ID.                                     |
|      subcommand | 0x08                                                             |
|     pvRequestIF | pvRequest Field description.                                     |
|       pvRequest | pvRequest structure.                                             |

Channel put init
request.

|           Member | Description                                        |
| ---------------: | -------------------------------------------------- |
|        requestID | Request ID, same as in request message.            |
|       subcommand | 0x08, same as in request message.                  |
|           status | Completion status.                                 |
| pvPutStructureIF | pvPutStructure (data container) Field description. |

Channel put init response.

After a put request is successfully initialized, the client can issue
actual put request(s) on the channel.

    struct channelPutRequest {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x00 for PUT; 0x10 mask for DESTROY;
        BitSet toPutBitSet;
        PVField pvPutStructureData;
    };
    
    struct channelPutResponse {
        int requestID;
        byte subcommand;
        Status status;
    };

|             Member | Description                                                      |
| -----------------: | ---------------------------------------------------------------- |
|    serverChannelID | Server generated channel ID, same as in create channel response. |
|          requestID | Request ID, same as in init message.                             |
|         subcommand | 0x00 for PUT, additional 0x10 mask for DESTROY.                  |
|        toPutBitSet | To-put BitSet for pvPutStructureData.                            |
| pvPutStructureData | Data to put structure.                                           |

Channel put request.

|     Member | Description                             |
| ---------: | --------------------------------------- |
|  requestID | Request ID, same as in request message. |
| subcommand | Same as in request message.             |
|     status | Completion status.                      |

Channel put response.

A "get-put" request retrieves the remote put structure. This MAY be used
by user applications to show data that was set the last time by the
application.

    struct channelGetPutRequest {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x40;
    };
    
    struct channelGetPutResponse {
        int requestID;
        byte subcommand;
        Status status;
        [if status.type == OK | WARNING] PVField pvPutStructureData;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Request ID, same as in init message.                             |
|      subcommand | 0x40.                                                            |

Channel get put request.

|             Member | Description                             |
| -----------------: | --------------------------------------- |
|          requestID | Request ID, same as in request message. |
|         subcommand | Same as in request message.             |
|             status | Completion status.                      |
| pvPutStructureData | Remote put data structure.              |

Channel get put response.

### Channel put-get (0x0C)

A "channel put-get" set of messages are used to set (put) data to the
channel and then immediately retrieve data from the channel. Channels
are usually "processed" or "updated" by their host between put and get,
so that the get reflects changes in the process variable's state.

    struct channelPutGetRequestInit {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x08;
        FieldDesc pvRequestIF;
        PVField pvRequest;
    };
    
    struct channelPutGetResponseInit {
        int requestID;
        byte subcommand; 
        Status status;
        [if status.type == OK | WARNING] FieldDesc pvPutStructureIF;
        [if status.type == OK | WARNING] FieldDesc pvGetStructureIF;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Client generated request ID.                                     |
|      subcommand | 0x08                                                             |
|     pvRequestIF | pvRequest Field description.                                     |
|       pvRequest | pvRequest structure.                                             |

Channel put-get init
request.

|           Member | Description                                        |
| ---------------: | -------------------------------------------------- |
|        requestID | Request ID, same as in request message.            |
|       subcommand | 0x08, same as in request message.                  |
|           status | Completion status.                                 |
| pvPutStructureIF | pvPutStructure (data container) Field description. |
| pvGetStructureIF | pvGetStructure (data container) Field description. |

Channel put-get init response.

After a put-get request is successfully initialized, the client can
issue actual put-get request(s) on the channel.

    struct channelPutGetRequest {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x00 for PUT_GET; 0x10 mask for DESTROY;
        BitSet toPutBitSet;
        PVField pvPutStructureData;
    };
    
    struct channelPutGetResponse {
        int requestID;
        byte subcommand;
        Status status;
        [if status.type == OK | WARNING] PVField pvGetStructureData;
    };

|             Member | Description                                                      |
| -----------------: | ---------------------------------------------------------------- |
|    serverChannelID | Server generated channel ID, same as in create channel response. |
|          requestID | Request ID, same as in init message.                             |
|         subcommand | 0x00 for PUT\_GET, additional 0x01 mask for DESTROY.             |
|        toPutBitSet | To-put BitSet for pvPutStructureData.                            |
| pvPutStructureData | Data to put structure.                                           |

Channel put-get request.

|             Member | Description                             |
| -----------------: | --------------------------------------- |
|          requestID | Request ID, same as in request message. |
|         subcommand | Same as in request message.             |
|             status | Completion status.                      |
| pvGetStructureData | Get data structure.                     |

Channel put-get response.

A "get-put" request retrieves the remote put structure. This MAY be used
by user applications to show data that was set the last time by the
application.

    struct channelGetPutRequest {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x80;
    };
    
    struct channelGetPutResponse {
        int requestID;
        byte subcommand;
        Status status;
        [if status.type == OK | WARNING] PVField pvPutStructureData;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Request ID, same as in init message.                             |
|      subcommand | 0x80.                                                            |

Channel get put request.

|             Member | Description                             |
| -----------------: | --------------------------------------- |
|          requestID | Request ID, same as in request message. |
|         subcommand | Same as in request message.             |
|             status | Completion status.                      |
| pvPutStructureData | Remote put data structure.              |

Channel get put response.

A "get-get" request retrieves remote get structure. This MAY be used by
user applications to show data that was retrieved the last time.

    struct channelGetGetRequest {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x40;
    };
    
    struct channelGetGetResponse {
        int requestID;
        byte subcommand;
        Status status;
        [if status.type == OK | WARNING] PVField pvGetStructureData;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Request ID, same as in init message.                             |
|      subcommand | 0x40.                                                            |

Channel get get request.

|             Member | Description                             |
| -----------------: | --------------------------------------- |
|          requestID | Request ID, same as in request message. |
|         subcommand | Same as in request message.             |
|             status | Completion status.                      |
| pvGetStructureData | Remote get data structure.              |

Channel get get response.

### Channel monitor (0x0D)

The "channel monitor" set of messages are used by client agents to
indicate that they wish to be asynchronously informed of changes in the
state or values of the process variable of a channel. The subscribe
mechanism is employed.

    struct channelMonitorRequestInit {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x08;     // | 0x80 pipeline support  // TODO
        FieldDesc pvRequestIF;
        PVField pvRequest;
        if [subcommand & 0x80 == 0x80] int queueSize;
    };
    
    struct channelMonitorResponseInit {
        int requestID;
        byte subcommand;
        Status status;
        [if status.type == OK | WARNING] FieldDesc pvStructureIF;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Client generated request ID.                                     |
|      subcommand | 0x08                                                             |
|     pvRequestIF | pvRequest Field description.                                     |
|       pvRequest | pvRequest structure.                                             |

Channel monitor init request.

|        Member | Description                                     |
| ------------: | ----------------------------------------------- |
|     requestID | Request ID, same as in request message.         |
|    subcommand | 0x08, same as in request message.               |
|        status | Completion status.                              |
| pvStructureIF | pvStructure (data container) Field description. |

Channel monitor init response.

The pvRequest structure SHOULD be used to specify monitor queue size and
algorithm. How it may be used for those functions is not defined by
pvAccess, and so would be implementation defined.

After monitor request is successfully initialized, the client can issue
the actual monitor request(s).

The following messages MUST be used to start (resume) or stop (suspend)
monitoring and to destroy monitor requests (subscription):

    struct channelStartMonitorRequest {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x44;
    };

    struct channelStopMonitorRequest {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x04;
    };

    struct channelDestroyMonitorRequest {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x10;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Client generated request ID.                                     |
|      subcommand | 0x44 for START, 0x04 for STOP, 0x10 for DESTROY.                 |

Channel monitor requests.

The response for monitor requests above has the following form:

    struct channelMonitorResponse {
        int requestID;
        byte subcommand = 0x00;
        BitSet changedBitSet;
        PVField pvStructureData;
        BitSet overrunBitSet;
    };

// TODO

    struct channelMonitorReportQueueSize {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x80;
        int nfree;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
|       requestID | Request ID, same as in monitor init request message.             |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Client generated request ID.                                     |
|      subcommand | 0x00.                                                            |
|   changedBitSet | Changed BitSet for pvStructureData.                              |
| pvStructureData | Data structure.                                                  |
|   overrunBitSet | BitSet indicating overrun fields.                                |

Channel monitor response.

The changedBitSet lists all elements of the channel data that has changed,
i.e. the following pvStructureData contains only the serialization for those
changed elements.
Note that the changedBitSet may address the same element more than once.
For example, a bitset {0, 1, 2} indicates that the complete structure has changed
(bit 0), and additionally indicates a change in elements 1 and 2, which might be
the first two elements of that structure.
The pvStructureData will only contain the complete structure data once,
it will not repeat data for elements 1 and 2, since they are already contained
in the serialized data addressed by bit 0.


### Channel array (0x0E)

A "channel array" set of messages are used to handle remote array
values. Requests allow a client agent to: retrieve (get) and set (put)
data from/to the array, and to change the array's length (number of
valid elements in the array).

    struct channelArrayRequestInit {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x08;
        FieldDesc pvRequestIF;
        PVField pvRequest;
    };
    
    struct channelArrayResponseInit {
        int requestID;
        byte subcommand;
        Status status;
        [if status.type == OK | WARNING] FieldDesc pvArrayIF;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Client generated request ID.                                     |
|      subcommand | 0x08                                                             |
|     pvRequestIF | pvRequest Field description.                                     |
|       pvRequest | pvRequest structure.                                             |

Channel array init request.

|     Member | Description                                 |
| ---------: | ------------------------------------------- |
|  requestID | Request ID, same as in request message.     |
| subcommand | 0x08, same as in request message.           |
|     status | Completion status.                          |
|  pvArrayIF | pvArray (data container) Field description. |

Channel array init response.

After an array request is successfully initialized, the client can issue
the actual array request(s).

    struct channelGetArrayRequest {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x40 mask for GET; 0x10 mask for DESTROY;
        size offset;
        size count;
    };
    
    struct channelGetArrayResponse {
        int requestID;
        byte subcommand;
        Status status;
        [if status.type == OK | WARNING] PVField pvArrayData;
    };

|          Member | Description                                                                |
| --------------: | -------------------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response.           |
|       requestID | Request ID, same as in init message.                                       |
|      subcommand | 0x40 for GET, additional 0x10 mask for DESTROY.                            |
|          offset | Offset from the beginning of the array.                                    |
|           count | Number of elements requested, 0 means form offset to the end of the array. |

Channel array get request.

|      Member | Description                             |
| ----------: | --------------------------------------- |
|   requestID | Request ID, same as in request message. |
|  subcommand | Same as in request message.             |
|      status | Completion status.                      |
| pvArrayData | Data array.                             |

Channel array get response.

    struct channelPutArrayRequest {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x00 mask for PUT; 0x10 mask for DESTROY;
        size offset;
        PVField pvArrayData;
    };
    
    struct channelPutArrayResponse {
        int requestID;
        byte subcommand;
        Status status;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Request ID, same as in init message.                             |
|      subcommand | 0x00 for PUT, additional 0x10 mask for DESTROY.                  |
|          offset | Offset from the beginning of the array.                          |
|     pvArrayData | Subarray to be put.                                              |

Channel array put request.

|     Member | Description                             |
| ---------: | --------------------------------------- |
|  requestID | Request ID, same as in request message. |
| subcommand | Same as in request message.             |
|     status | Completion status.                      |

Channel array put response.

/// TODO GetLength is missing, fix the codes \!\!\!

    struct channelSetLengthRequest {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x80 mask for SET_LENGTH; 0x10 mask for DESTROY;
        size length;
    };
    
    struct channelSetLengthResponse {
        int requestID;
        byte subcommand;
        Status status;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Request ID, same as in init message.                             |
|      subcommand | 0x40 for GET, additional 0x10 mask for DESTROY.                  |
|          length | New length.                                                      |

Channel array set length request.

|     Member | Description                             |
| ---------: | --------------------------------------- |
|  requestID | Request ID, same as in request message. |
| subcommand | Same as in request message.             |
|     status | Completion status.                      |

Channel array set length response.

### Destroy request (0xF)

A "destroy request" messages is used destroy any request instance, i.e.
an instance with requestID.

    // destroys any request with given requestID
    struct destroyRequest {
        int serverChannelID;
        int requestID;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Request ID, same as in request init message.                     |

Destroy request.

### Channel process (0x10)

A "channel process" set of messages are used to indicate to the server
that the computation actions associated with a channel should be
executed. In the language of EPICS, this means that the channel should
be "processed".

    struct channelProcessRequestInit {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x08;
        FieldDesc pvRequestIF;
        [if serverStatusIF != NULL_TYPE_CODE] PVField pvRequest;
    };
    
    struct channelProcessResponseInit {
        int requestID;
        byte subcommand;
        Status status;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Client generated request ID.                                     |
|      subcommand | 0x08                                                             |
|     pvRequestIF | Optional pvRequest Field description, NULL\_TYPE\_CODE is none.  |
|       pvRequest | Optional pvRequest structure.                                    |

Channel process init request.

|     Member | Description                             |
| ---------: | --------------------------------------- |
|  requestID | Request ID, same as in request message. |
| subcommand | 0x08, same as in request message.       |
|     status | Completion status.                      |

Channel process init response.

After a process request is successfully initialized, the client can
issue the actual process request(s).

    struct channelProcessRequest {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x00 mask for PROCESS; 0x10 mask for DESTROY;
    };
    
    struct channelProcessResponse {
        int requestID;
        byte subcommand;
        Status status;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Request ID, same as in init message.                             |
|      subcommand | 0x00 for PROCESS, additional 0x10 mask for DESTROY.              |

Channel proces request.

|     Member | Description                             |
| ---------: | --------------------------------------- |
|  requestID | Request ID, same as in request message. |
| subcommand | Same as in request message.             |
|     status | Completion status.                      |

Channel process response.

### Get channel type introspection data (0x11)

A "get channel type introspection data" message is used to retrieve a
channel's type introspection data, i.e. a description of all the
channel's fields and their data types.

    struct channelGetFieldRequest {
        int serverChannelID;
        int requestID;
        string subFieldName;  // entire record if empty
    };
    
    struct channelGetFieldResponse {
        int requestID;
        Status status;
        [if status.type == OK | WARNING] FieldDesc subFieldIF;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Client generated request ID.                                     |
|    subFieldName | Name of the subfield to get or entire record if empty.           |

Get channel introspection data request.

|     Member | Description                             |
| ---------: | --------------------------------------- |
|  requestID | Request ID, same as in request message. |
|     status | Completion status.                      |
| subFieldIF | Requested field introspection data.     |

Get channel introspection data response.

### Message (0x12)

A "message" message is used by a server to provide to a client human
readable text regarding the status of a specific request. This message
MUST NOT be used to report request completion status.

    struct message {
        int requestID;
        byte messageType; // info = 0, warning = 1, error = 2, fatalError = 3
        string message;
    };

|      Member | Description        |
| ----------: | ------------------ |
|   requestID | Request ID.        |
| messageType | Message type enum. |
|     message | Message.           |

Message response.

### Channel RPC (0x14)

The "channel RPC" set of messages are used to provide remote procedure
call (RPC) support over pvAccess.

    struct channelRPCRequestInit {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x08;
        FieldDesc pvRequestIF;
        PVField pvRequest;
    };
    
    struct channelRPCResponseInit {
        int requestID;
        byte subcommand;
        Status status;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Client generated request ID.                                     |
|      subcommand | 0x08                                                             |
|     pvRequestIF | pvRequest Field description.                                     |
|       pvRequest | pvRequest structure.                                             |

Channel RPC init request.

|     Member | Description                             |
| ---------: | --------------------------------------- |
|  requestID | Request ID, same as in request message. |
| subcommand | 0x08, same as in request message.       |
|     status | Completion status.                      |

Channel RPC init response.

After a RPC request is successfully initialized, the client can issue
actual RPC request(s).

    struct channelRPCRequest {
        int serverChannelID;
        int requestID;
        byte subcommand = 0x00 mask for RPC; 0x10 mask for DESTROY;
        FieldDesc pvStructureIF;
        PVField pvStructureData;
    };
    
    struct channelRPCResponse {
        int requestID;
        byte subcommand;
        Status status;
        [if status.type == OK | WARNING] FieldDesc pvResponseIF;
        [if status.type == OK | WARNING] PVField pvResponseData;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Request ID, same as in init message.                             |
|      subcommand | 0x00 for RPC, additional 0x10 mask for DESTROY.                  |
|   pvStructureIF | pvStructureData Field description.                               |
| pvStructureData | Argument data structure.                                         |

Channel RPC request.

|         Member | Description                             |
| -------------: | --------------------------------------- |
|      requestID | Request ID, same as in request message. |
|     subcommand | Same as in request message.             |
|         status | Completion status.                      |
|   pvResponseIF | pvResponseDataField description.        |
| pvResponseData | Response data structure.                |

Channel RPC response.

### Cancel request (0x15)

A "cancel request" messages is used cancel any pending request, i.e. an
instance with requestID.

    // cancel any request with given requestID
    struct cancelRequest {
        int serverChannelID;
        int requestID;
    };

|          Member | Description                                                      |
| --------------: | ---------------------------------------------------------------- |
| serverChannelID | Server generated channel ID, same as in create channel response. |
|       requestID | Request ID, same as in request init message.                     |

Cancel request.



### Origin tag (0x16)

Unicast search request will only be received by the last socket that listens
to the UDP port. If a client or a server receives a search request marked with
the unicast bit set in the search flags, it must therefore forward it to the
local multicast address to allow other servers on the same host to see them.

When forwarding the search request, the forwarded request needs to contain the
address of the original sender, since the 'source' seen by the receiver would
be the forwarder and not the original sender.
For what it's worth, the forwarder can prefix the forwarded search request
with its own address in an origin-tag message.
The UDP packet will thus contain two messages: The origin tag and the forwarded search request

    // Indicate who forwarded the search request
    struct originTag {
        byte[16] forwarderAddress;
    };

TODO: Why? Receiver can see who forwarded the message via the message 'source'.

## Control Messages

This section describes the message payloads for control messages. Each
subsection describes a single message command
(*pvAccessHeader.messageCommand*).

Control messages have no payload and are used internally by the
protocol, for instance to handle byte order management and flow control.

The payload size field contains control message specific values.

### Mark Total Byte Sent (0x00)

The payload size field holds the value of the total bytes sent. The
client SHOULD respond with an acknowledgment control message (0x01) as
soon as possible.

### Acknowledge Total Bytes Received (0x01)

The payload size field holds the acknowledge value of total bytes
received. This must match the previously received marked value as
described above.

### Set byte order (0x02)

The 7-th bit of a header flags field indicates the server's selected
byte order for the connection on which this message was received. Client
MUST encode all the messages sent via this connection using this byte
order.  
The client's decoding byte order depends on the payload size field value
as
follows:

| Payload Size Field Value | Meaning                                                                                                         |
| ------------------------ | --------------------------------------------------------------------------------------------------------------- |
| 0x00000000               | Client MUST decode all the messages received via this connection using server's selected byte order.            |
| 0xFFFFFFFF               | Client MUST decode all the messages sent received this connection as indicated by each message byte order flag. |

Client Decoding

This MUST be the first message sent by a server when connection is
established. For connection-less protocols this message is not sent and
byte order is determined per message using its byte order flag.

NOTE: this message is byte order independent.

### Echo request (0x03)

Diagnostic/test echo message. The receiver should respond with an Echo
response (0x04) message with the same payload size field value.

### Echo response (0x04)

Response to a echo request. The payload size field contains the same
value as in the request message.

## Future Protocol Changes/Updates

The following are known items that should be specified in future
revisions:

  - "one-phase" get/put/get-put/process
  - immutable fields support, cache implemented for values (useful for
    enums)
  - optimized packed Monitor responses
  - bulk message transfer/trottle public API
  - access rights
  - etc.

## Missing Aspects

The following aspects are missing in the current revision of the
specification and will be specified in future revisions:

  - structure/content of pvRequestIF/pvRequest fields
  - offset and count fields of channelArray request should be of type
    'size', however 'size' cannot be negative
  - update Communication Example section to show messages

## Bibliography

bib:caref

EPICS R3.14 Channel Access Reference Manual, J.O. Hill, R. Lange, 2002,
<http://www.aps.anl.gov/epics/base/R3-14/8-docs/CAref.html>

bib:pvdatarefcpp

EPICS pvDataCPP \[pvData C++ Programmers Reference Manual\], M. Kraimer,
2011 under development,
<http://epics-pvdata.sourceforge.net/docbuild/pvDataCPP/tip/documentation/pvDataCPP.html>

bib:pvdatarefjava

EPICS pvDataJava \[pvData Java Programmers Reference Manual\], M.
Kraimer, 2011 under development,
<http://epics-pvdata.sourceforge.net/docbuild/pvDataJava/tip/documentation/pvDataJava.html>

bib:ieee754wiki

IEEE 754-2008, Wikipedia article, April 2012,
<http://en.wikipedia.org/wiki/IEEE_754-1985>