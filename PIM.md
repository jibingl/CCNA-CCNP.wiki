# Protocol Independent Multicast

A family of routing protocols used to efficiently distribute multicast traffic (one-to-many or many-to-many data streams) across IP networks.

## PIM Modes

PIM operates in several distinct modes depending on how receivers are distributed across the network and how data paths are built.

PIM Mode | Traffic Distribution Model | Key Characteristics & Mechanics
-- | -- | --
PIM Sparse Mode (PIM-SM) | Pull Model (Explicit Join) | Traffic is sent only to routers that actively request it. It relies on a central node called a Rendezvous Point (RP) to connect sources and receivers. Ideal for sparse receiver networks.
PIM Source-Specific Multicast (PIM-SSM) | Direct Pull (No RP Needed) | Receivers explicitly request traffic from a specific source (S,G). It bypasses the need for an RP entirely, making it highly secure and efficient for modern deployments.
PIM Dense Mode (PIM-DM) | Push Model (Flood & Prune) | Traffic is flooded to every corner of the network. Routers with no active receivers must explicitly send "prune" messages to stop the flow. Rarely used today due to high bandwidth waste.

## RPF


## Multicast Trees

PIM constructs trees to deliver data:
- **Shared Tree (*,G)**: Used in PIM-SM to route traffic from any source through the Rendezvous Point to the receivers.
- **Source Tree (S,G)**: A direct shortest-path tree (SPT) from the specific source to the receivers, bypassing the RP to reduce latency.