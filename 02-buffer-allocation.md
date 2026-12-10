# 2. Sub-sequence: buffer (packet) allocation

Source: DriveOS 7.2.5 QNX SDK developer guide, NvSci › Streaming. The diagrams follow the documented API contract, not NvSciStream internals. See the [README](README.md) for the legend.

Part of [1. Stream initialization](01-stream-initialization.md), phase 3.

```mermaid
%%{init: {"sequence": {"wrap": true, "width": 200, "noteMargin": 12, "messageMargin": 40}}}%%
sequenceDiagram
    autonumber
    participant PA as Producer app
    participant P as Producer block
    participant PoA as Pool app
    participant Pool as Pool block (primary)
    participant S as Intermediate blocks
    participant C as Consumer block(s)
    participant CA as Consumer app(s)

    Note over PA,CA: Precondition: each block has received the Connected event

    rect rgb(235,245,255)
    Note over PA,CA: A. Endpoints export element capabilities and requirements
    PA->>PA: For each data type it can produce, query the driver for a write-capable NvSciBufAttrList (or set a CPU-access attr list)
    loop each producible element
        PA->>P: NvSciStreamBlockElementAttrSet(userType, bufAttrList)
    end
    PA->>P: SetupStatusSet(NvSciStreamSetup_ElementExport)
    CA->>CA: For each required data type, query the driver for a read-capable NvSciBufAttrList
    loop each required element
        CA->>C: NvSciStreamBlockElementAttrSet(userType, bufAttrList)
    end
    CA->>C: SetupStatusSet(NvSciStreamSetup_ElementExport)
    Note right of CA: Caller keeps the attr list. The stream duplicates it, and indices are assigned automatically.
    C->>S: Consumer element list
    S->>S: Multicast merges same-type elements across consumers. IPC exports and imports them and may transform attributes. Memory-boundary IPC replaces memory-access attributes with copy-engine ones.
    P->>Pool: Producer element list
    S->>Pool: Combined consumer element list
    end

    rect rgb(240,255,240)
    Note over PA,CA: B. Pool reconciles the packet layout
    Pool-->>PoA: NvSciStreamEventType_Elements (after the producer and all consumers have exported)
    PoA->>Pool: ElementCountGet / ElementAttrGet(queryBlockType = Producer or Consumer, index)
    PoA->>PoA: For each type the producer provides and a consumer needs, NvSciBufAttrListReconcile. Drop types no consumer needs. If a consumer's type is unavailable, report an error or apply app-defined alternatives.
    PoA->>Pool: SetupStatusSet(NvSciStreamSetup_ElementImport)
    loop each final element
        PoA->>Pool: NvSciStreamBlockElementAttrSet(userType, reconciledAttrList) [WithCrc for ASIL]
    end
    PoA->>Pool: SetupStatusSet(NvSciStreamSetup_ElementExport)
    Pool->>P: Final packet layout
    Pool->>S: Final packet layout
    S->>C: Final layout (transformed across IPC as needed)
    P-->>PA: NvSciStreamEventType_Elements
    C-->>CA: NvSciStreamEventType_Elements
    PA->>P: ElementCountGet / ElementAttrGet
    CA->>C: ElementCountGet / ElementAttrGet
    opt Consumer does not need an element
        CA->>C: NvSciStreamBlockElementUsageSet(elemIndex, false)
    end
    PA->>P: SetupStatusSet(NvSciStreamSetup_ElementImport)
    CA->>C: SetupStatusSet(NvSciStreamSetup_ElementImport)
    Note over PA,CA: Elements also enables ElementWaiterAttrSet, so the sync sub-sequence can start here
    end

    rect rgb(255,248,235)
    Note over PA,CA: C. Pool allocates and exports packets
    loop numPackets (fixed at StaticPoolCreate. Extra packets are an error.)
        PoA->>Pool: NvSciStreamPoolPacketCreate(cookie != 0) returns packet handle
        loop each element
            PoA->>PoA: NvSciBufObjAlloc(reconciledAttrList[elem])
            PoA->>Pool: NvSciStreamPoolPacketInsertBuffer(handle, elemIndex, bufObj) [WithCrc]
            Note right of PoA: The stream duplicates bufObj, so the app may free its handle
        end
        PoA->>Pool: NvSciStreamPoolPacketComplete(handle)
        Pool->>P: New packet
        Pool->>S: New packet (IPC exports and imports buffers)
        S->>C: New packet (skips elements marked unused)
        P-->>PA: NvSciStreamEventType_PacketCreate
        C-->>CA: NvSciStreamEventType_PacketCreate
        PA->>P: PacketNewHandleGet, then PacketBufferGet(handle, elem) for each element
        CA->>C: PacketNewHandleGet, then PacketBufferGet(handle, elem) for each element
        PA->>PA: Map buffers into the producer driver (write)
        CA->>CA: Map buffers into the consumer driver (read)
        PA->>P: NvSciStreamBlockPacketStatusSet(handle, producerCookie, Success or error)
        CA->>C: NvSciStreamBlockPacketStatusSet(handle, consumerCookie, Success or error)
        P->>Pool: Status
        C->>S: Status
        S->>Pool: Status (aggregated per consumer)
        Pool-->>PoA: NvSciStreamEventType_PacketStatus
        PoA->>Pool: NvSciStreamPoolPacketStatusAcceptGet(handle)
        opt Not accepted
            PoA->>Pool: NvSciStreamPoolPacketStatusValueGet(handle, queryBlockType, index)
        end
    end
    Note right of PoA: In ASIL mode, create the next packet only after the previous packet's status arrives
    PoA->>Pool: SetupStatusSet(NvSciStreamSetup_PacketExport) after creating every packet
    P-->>PA: NvSciStreamEventType_PacketsComplete
    C-->>CA: NvSciStreamEventType_PacketsComplete
    PA->>P: SetupStatusSet(NvSciStreamSetup_PacketImport)
    CA->>C: SetupStatusSet(NvSciStreamSetup_PacketImport)
    PoA->>Pool: SetupStatusSet(NvSciStreamSetup_PacketImport) after receiving status for every packet
    end

    opt Memory-boundary IPC: secondary pool attached to IpcDst
        Note over S,CA: Receives consumer element events immediately. The producer-side event waits for the primary pool's final layout. Its app gets that layout from Elements, calls ElementImport, then runs step C for the downstream packet set.
    end
```
