# ADR-004: Distributed roles and renderer-only nodes

Status: Accepted in principle

No dedicated server shall be mandatory for a full-featured installation. A single full-featured device can operate independently on the home network. Roles are independent of physical devices: renderer, coordinator, source, controller and optional service host. Multiple roles may coexist on one device; ultra-low-cost rendering-only nodes may depend on a compatible source/coordinator. Capability advertisement and the same open interfaces apply to all nodes, regardless of hardware or operating system.

The exact coordination, failover, ownership and capability negotiation protocols remain to be specified. The system must accommodate a small MCU renderer without requiring Linux or the entire platform stack.
