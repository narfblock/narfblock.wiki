# Design Goals

TCP has a few goals, none of which align with real-time game networking.
TCP's main goal is reliable, in-order transport that maximizes available bandwidth without congesting the link.

Real-time game networking has an entirely different goal: minimizing latency.
Reliability is less important, since game state information becomes outdated quickly, and resending old data is wasteful and causes added latency in a strictly in-order transport layer like TCP.
Old game state packets should simply be discarded rather than retransmitted.
Reliability is required for certain information, but this can be an optional feature and can be implemented in a way that does not block delivery of time-sensitive state updates.
Filling the link's bandwidth is also not a goal; ideally, the game should use only the minimum bandwidth required to keep the game state in sync.
This means that complicated congestion control and flow control are not required, allowing the protocol and its implementation to be simpler.

## Napkin Math

For a rough estimate of how much data can be sent per tick, per client in a networked game, consider this example.
Say the server is hosted on a residential broadband connection with 5 Mbit/s upload speed and is expected to host 5 remote clients.
This means the server can use up to 1 Mbit/s to send game state updates per client.
If the server is sending 60 updates per second, that means each update can be around 2000 bytes:

    1000000 bits |     1 s      |   1 byte
    ------------ | ------------ | --------- = 2083.33333... bytes per update
        1 s      |  60 updates  |   8 bits

Some overhead must be reserved for packet headers, so this is not an exact figure, but it is in the right ballpark.

## Encoding Ideas

Cleverly encoding the representation of game state updates should help keep the required size of updates small.
General-purpose compression like DEFLATE or LZ4 may be useful as well, but initial focus should be on minimizing the total amount of data to be sent before any compression is applied.

### Entity Properties

* Position: naive encoding is 3 floats at 4 bytes each.
* Orientation: this can be just yaw and pitch (2x4 = 8 bytes), since we don't allow entities to roll. Is 8 bits per component enough accuracy for smooth client-side display?
* Velocity: 3 floats again, but maybe clamp velocity to some max value to reduce the necessary range and encode in a smaller format.  Do clients even need to know velocity?  It can be inferred from position updates.

### Chunks

A naive full chunk update for a 16x16x16 chunk is 4096 bytes just for block data, or 8192 if 16-bit block IDs are used.
General-purpose compression (even something basic like RLE) should be useful in reducing this, possibly with the help of reordering in a zigzag pattern like video codecs use to keep blocks that are nearby in 3D space nearby in the encoded byte stream as well, improving the likelihood of matches being found by the later compression step.