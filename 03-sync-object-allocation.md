# 3. Sub-sequence: synchronization object allocation

Source: DriveOS 7.2.5 QNX SDK developer guide, NvSci › Streaming. The diagrams follow the documented API contract, not NvSciStream internals. See the [README](README.md) for the legend.

Part of [1. Stream initialization](01-stream-initialization.md), phase 3. The process is symmetric. Each endpoint sends its waiter requirements, then receives the opposite endpoint's waiter requirements, allocates its own signaler objects, and exports them.

```mermaid
%%{init: {"sequence": {"wrap": true, "width": 200, "noteMargin": 12, "messageMargin": 40}}}%%
sequenceDiagram
    autonumber
    participant PA as Producer app
    participant P as Producer block
    participant S as Intermediate blocks
    participant C as Consumer block(s)
    participant CA as Consumer app(s)

    Note over PA,CA: Precondition: each endpoint has received the Elements event (diagram 2, step B), so element indices are known

    rect rgb(235,245,255)
    Note over PA,CA: A. Determine requirements and export waiter attributes
    PA->>PA: Query driver signaler attrs (keep locally) and waiter attrs. A CPU writer needs no signaler. A CPU waiter sets NeedCpuAccess.
    CA->>CA: Query driver signaler attrs (keep locally) and waiter attrs
    loop each element
        PA->>P: NvSciStreamBlockElementWaiterAttrSet(elemIndex, waitAttrs or NULL)
        CA->>C: NvSciStreamBlockElementWaiterAttrSet(elemIndex, waitAttrs or NULL)
    end
    Note over PA,CA: NULL means this endpoint needs the element synchronously, with no fence (for example, CPU metadata)
    PA->>P: SetupStatusSet(NvSciStreamSetup_WaiterAttrExport)
    CA->>C: SetupStatusSet(NvSciStreamSetup_WaiterAttrExport)
    P->>S: Producer waiter attrs
    S->>C: Producer waiter attrs (transformed across IPC)
    C->>S: Consumer waiter attrs
    S->>P: Consumer waiter attrs (Multicast merges them into one list per element)
    Note over S: Memory-boundary IPC does not forward sync requirements. Each IPC block uses its own copy requirements and may create copy sync objects for its local endpoint.
    end

    rect rgb(240,255,240)
    Note over PA,CA: B. Receive opposite waiter attrs, reconcile, and allocate signaler objects
    P-->>PA: NvSciStreamEventType_WaiterAttr
    C-->>CA: NvSciStreamEventType_WaiterAttr
    loop each element
        PA->>P: NvSciStreamBlockElementWaiterAttrGet(elemIndex)
        alt NULL (synchronous element)
            PA->>PA: Do not allocate. Before Present, CPU-wait until this element is written.
        else waiter attrs
            PA->>PA: NvSciSyncAttrListReconcile(own signaler attrs + consumer waiter attrs), NvSciSyncObjAlloc, then map as signaler in the driver
        end
        CA->>C: NvSciStreamBlockElementWaiterAttrGet(elemIndex)
        alt NULL (synchronous element)
            CA->>CA: Do not allocate. Before Release, CPU-wait until reading finishes.
        else waiter attrs
            CA->>CA: NvSciSyncAttrListReconcile(own signaler attrs + producer waiter attrs), NvSciSyncObjAlloc, then map as signaler in the driver
        end
    end
    Note right of CA: The app owns retrieved attr lists and frees them. Allocate one sync object for each asynchronous element.
    PA->>P: SetupStatusSet(NvSciStreamSetup_WaiterAttrImport)
    CA->>C: SetupStatusSet(NvSciStreamSetup_WaiterAttrImport)
    end

    rect rgb(255,248,235)
    Note over PA,CA: C. Exchange signaler objects
    loop each asynchronous element
        PA->>P: NvSciStreamBlockElementSignalObjSet(elemIndex, syncObj) [WithCrc]
        CA->>C: NvSciStreamBlockElementSignalObjSet(elemIndex, syncObj) [WithCrc]
    end
    PA->>P: SetupStatusSet(NvSciStreamSetup_SignalObjExport)
    CA->>C: SetupStatusSet(NvSciStreamSetup_SignalObjExport)
    P->>S: Producer sync objects
    S->>C: Producer sync objects (sent to every consumer)
    C->>S: Consumer sync objects
    S->>P: Consumer sync objects (one list for each element across consumers)
    Note over S: The stream may replace objects with its own if it performs an intermediate copy
    P-->>PA: NvSciStreamEventType_SignalObj
    C-->>CA: NvSciStreamEventType_SignalObj
    loop each consumer index x element
        PA->>P: NvSciStreamBlockElementSignalObjGet(queryBlockIndex, elemIndex)
        PA->>PA: Map as waiter (used for consumer prefences). For NULL, apply the synchronous-access rule.
    end
    loop each element (producer index 0)
        CA->>C: NvSciStreamBlockElementSignalObjGet(0, elemIndex)
        CA->>CA: Map as waiter (used for producer prefences)
    end
    PA->>P: SetupStatusSet(NvSciStreamSetup_SignalObjImport)
    CA->>C: SetupStatusSet(NvSciStreamSetup_SignalObjImport)
    end
    Note over PA,CA: Sync setup is done. When buffer setup is also done, every block receives SetupComplete.
```
