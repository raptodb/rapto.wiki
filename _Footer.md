# The Rapto database

Rapto is a key-value database with an in-memory management system optimized for efficiency. Disk persistence is configurable and automatically compressed using the LZ4 algorithm. Primarily developed in Zig, Rapto aims to ensure computational performance and minimize RAM resource usage.

## Data Types
Rapto supports fundamental data types such as 64-bit `integer` and `decimal`, and `string` with a maximum size of 2^32 for text or serialized complex values. <br>
The choice of these simple types offers both flexibility and high performance.

## Storage Structure and Applications
What distinguishes Rapto is the Transposition Heuristic structure, which manages data with hierarchical priority and optimizes memory usage for different workloads. <br>
This design ensures low overhead and is suited for more limited purposes such as real-time applications or generally for frequent interaction with a small set of well-managed keys.

## Architecture and Concurrency
Query resolution and client response handling are single-threaded. Multi-threading is enabled for lightweight functions unrelated to queries; the number of threads scales with the number of connected clients. <br>
Queries are processed in chronological order and managed through an efficient queue system designed to avoid complexities associated with locking mechanisms.

## Persistence and Compression
The on-disk format is proprietary to Rapto and optimized to occupy minimal space while ensuring high IO speed. The format stores data in structured buffers preceded by variable-length headers. <br>
Compression is handled by the LZ4 algorithm and is automated during disk IO processes. Compression is not applied to in-memory data to prioritize performance.

## Memory Monitoring and Management
The allocator includes a memory tracking system that provides transparency and real-time control of allocations through specific queries such as MEM.
Memory used by Rapto can also be pre-allocated at program startup via a flag to improve performance and prevent out-of-memory (OOM) errors.

## Save System
Saving can be automatic and configurable based on delay and the number of changes, manual through the server interface, or triggered by queries.
Optionally, persistence can be disabled via a specific flag.

## Security
No encryption mechanisms are implemented internally; external solutions such as encrypted tunnels and VPNs are recommended.

## Compatibility
The database is currently supported exclusively on GNU/Linux platforms. <br>
No plans exist to support other platforms in the foreseeable future.

# Contact and license
Contacts are available on `.mailmap` file of repository. <br>
Rapto software is licensed under the [BSD-3-Clause](LICENSE.md) license.

Copyright (c) raptodb <br>
Copyright (c) Andrea Vaccaro (President)