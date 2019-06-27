# pvAccess Protocol Specification

[Back to main](protocol)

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
