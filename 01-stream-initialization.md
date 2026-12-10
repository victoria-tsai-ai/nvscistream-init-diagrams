# 1. NvSciStream stream initialization

Source: DriveOS 7.2.5 QNX SDK developer guide, NvSci › Streaming. The diagrams follow the documented API contract, not NvSciStream internals. See the [README](README.md) for the legend.

Sub-sequences: [2. Buffer allocation](02-buffer-allocation.md) · [3. Sync object allocation](03-sync-object-allocation.md)

```mermaid
%%{init: {"sequence": {"wrap": true, "width": 200, "noteMargin": 12, "messageMargin": 40}}}%%
sequenceDiagram
    autonumber
    participant PA as Producer app
    participant PoA as Pool app (often the producer app)
    participant Pool as Pool block (static)
    participant P as Producer block
    participant S as Intermediate blocks (Multicast / Limiter / ReturnSync / PresentSync / IpcSrc-IpcDst)
    participant Q as Queue block (FIFO or Mailbox)
    participant C as Consumer block
    participant CA as Consumer app

    Note over PA,CA: Before startup, the integrator decides process placement, memory boundaries, FIFO vs mailbox, untrusted consumers (Limiter / ReturnSync), the IPC setup, element types (userType values), and the packet count

    rect rgb(235,245,255)
    Note over PA,CA: Phase 0: per-process prerequisites
    PA->>PA: NvSciBufModuleOpen / NvSciSyncModuleOpen
    CA->>CA: NvSciBufModuleOpen / NvSciSyncModuleOpen
    Note right of CA: Within a process, every buffer and sync object for a stream uses the same modules
    opt Cross-process stream
        PA->>CA: NvSciIpc channel setup and app-level validation
        Note over PA,CA: Drain unprocessed messages, reset the channel, then give the endpoint to NvSciStream. The app must not touch the channel again until the blocks are deleted.
    end
    opt Event-driven notification
        PA->>PA: Create NvSciEventService
        CA->>CA: Create NvSciEventService
    end
    end

    rect rgb(240,255,240)
    Note over PA,CA: Phase 1: block creation (in any order, interleaved with connections)
    PoA->>Pool: NvSciStreamStaticPoolCreate(numPackets)
    PA->>P: NvSciStreamProducerCreate(pool) [ProducerCreate2(crcValidate) for ASIL]
    PA->>S: MulticastCreate(outputCount) / LimiterCreate(maxPackets) / ReturnSyncCreate(syncModule) / PresentSyncCreate(syncModule)
    PA->>S: IpcSrcCreate(ipcEndpoint, syncModule, bufModule) [IpcSrcCreate2(..., queue) for memory boundary]
    CA->>S: IpcDstCreate(ipcEndpoint, syncModule, bufModule) [IpcDstCreate2(..., pool) for memory boundary]
    CA->>Q: NvSciStreamFifoQueueCreate / NvSciStreamMailboxQueueCreate
    CA->>C: NvSciStreamConsumerCreate(queue) [ConsumerCreate2(crcValidate) for ASIL]
    Note over Pool,Q: Pool and Queue are attached at creation and are never passed to BlockConnect

    opt Optional per-block configuration before the first other API call or connection
        PA->>P: NvSciStreamBlockEventServiceSetup(eventService) returns notifier
        CA->>C: NvSciStreamBlockEventServiceSetup(eventService) returns notifier
        PA->>S: NvSciStreamBlockInternalEventServiceSetup on IpcSrc/IpcDst
        Note right of S: Otherwise each IPC block creates its own event service and dispatch thread at connection
        PA->>P: NvSciStreamBlockUserInfoSet(userType, data)
        CA->>C: NvSciStreamBlockUserInfoSet(userType, data)
    end
    end

    rect rgb(255,248,235)
    Note over PA,CA: Phase 2: connection
    PA->>S: NvSciStreamBlockConnect(producer, firstDownstream)
    CA->>C: NvSciStreamBlockConnect(lastUpstream, consumer)
    Note over P,C: Each input and output can be connected once. The result must be a tree from one producer to one or more consumers.
    S-->>P: NvSciStreamEventType_Connected
    S-->>C: NvSciStreamEventType_Connected
    P-->>PA: Connected (other APIs on the block are unavailable before this)
    Pool-->>PoA: Connected
    C-->>CA: Connected
    opt Optional queries
        PA->>P: NvSciStreamBlockUserInfoGet(queryBlockType, index, userType)
        CA->>C: NvSciStreamBlockUserInfoGet(...) / NvSciStreamConsumerIndexGet (ASIL)
    end
    end

    rect rgb(250,240,255)
    Note over PA,CA: Phase 3: resource creation. Buffer and sync setup can run in either order or interleave, with one dependency: ElementWaiterAttrSet is available only after the Elements event.
    par Buffers
        Note over PoA,CA: See diagram 2 (buffer allocation)
    and Sync objects
        Note over PA,CA: See diagram 3 (sync object allocation)
    end
    opt ASIL-D / ASIL-B(D) CRC validation
        CA->>C: Validate objects, then write CRC data to its CRC element in packet 1
        CA->>C: SetupStatusSet(NvSciStreamSetup_CrcImport)
        P-->>PA: NvSciStreamEventType_Validate
        PA->>PA: Check magic, stream ID, consumer index, CRCs, and objects
        PA->>P: SetupStatusSet(NvSciStreamSetup_CrcImport) permits streaming
    end
    end

    Note over Pool,C: Requires pool PacketExport + PacketImport, endpoint PacketImport, and sync WaiterAttr/SignalObj import and export
    Pool-->>PoA: NvSciStreamEventType_SetupComplete
    P-->>PA: SetupComplete
    S-->>S: SetupComplete (every block receives it)
    C-->>CA: SetupComplete
    Pool->>P: Release packets to the producer
    P-->>PA: NvSciStreamEventType_PacketReady (one per packet), then streaming starts
```

## Late-attach / re-attach variant (multicast in the producer process)

```mermaid
%%{init: {"sequence": {"wrap": true, "width": 200, "noteMargin": 12, "messageMargin": 40}}}%%
sequenceDiagram
    autonumber
    participant PA as Producer app
    participant M as Multicast block
    participant Early as Early consumers
    participant Late as Late consumer

    PA->>M: NvSciStreamBlockSetupStatusSet(NvSciStreamSetup_Connect)
    Note over PA,Early: Run normal initialization with the connected consumers. Allocate buffers and sync objects for both the early and late consumers. Ignore NULL sync objects and empty fences from absent consumers.
    M-->>PA: SetupComplete
    Early->>Early: Streaming starts
    Late->>M: Connect a new consumer branch
    PA->>M: SetupStatusSet(NvSciStreamSetup_Connect) again
    Late->>Late: Same initialization steps, but no user endpoint info to the producer
    M-->>PA: NvSciStreamEventType_SignalObj (late consumers only)
    PA->>PA: ElementSignalObjGet for every consumer index. Skip NULL objects. For non-NULL objects, unregister the old object, then register the new one.
    PA->>M: SetupStatusSet(NvSciStreamSetup_SignalObjImport)
    Late->>Late: Join streaming. Early consumers are unaffected.
```
