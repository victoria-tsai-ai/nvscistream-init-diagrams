# NvSciStream initialization sequence diagrams

Sequence diagrams for stream initialization under the NvSciStream building-block model, based on the DriveOS 7.2.5 QNX SDK developer guide (NvSci › Streaming).

1. [Stream initialization](01-stream-initialization.md), including the late-attach / re-attach variant
2. [Buffer (packet) allocation](02-buffer-allocation.md)
3. [Synchronization object allocation](03-sync-object-allocation.md)

## Legend
- **App** participants are application components. **Block** participants are NvSciStream blocks.
- `S` is the chain of blocks between the endpoints: Multicast, Limiter, ReturnSync, PresentSync, and IpcSrc/IpcDst pairs. Leave out the blocks that a stream doesn't use.
- An event arrow `X -->> XA` means the app dequeues it with `NvSciStreamBlockEventQuery`. With NvSciEventService, the app waits on the block's `NvSciEventNotifier`, then queries every pending event. Spurious wakeups return `NvSciError_Timeout`.
- With several consumers, each consumer-side step runs once per consumer. Multicast merges the upstream results.

## Notes and gaps

- The guide lists Buffer Resources before Synchronization Resources, but says the two may run in either order or interleave. `NvSciStreamBlockElementWaiterAttrSet` becomes operational only after an endpoint queries `NvSciStreamEventType_Elements`, so sync requirements depend on the final buffer layout.
- `completed` in `NvSciStreamBlockSetupStatusSet` must currently be `true`.
- The guide does not state the exact order of `SetupComplete` events across blocks or how intermediate blocks route each message internally. The `S` arrows show logical data flow only.
- The guide does not specify the interface for the copy sync objects used by memory-boundary IPC. Diagram 3 marks that boundary only.
