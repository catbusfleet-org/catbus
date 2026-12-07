# Wire tag convention

For the optional shared-mailbox transport only. A subject tag is routing, not authentication. Use a privately configured production tag; do not publish live tags, filter names or seating maps. Public synthetic examples use `[CATBUS]`.

```text
[CATBUS] REQ: ping
[CATBUS] RES: pong
```

A private registry may retain lane, tag, owner and filter references; actual values stay in the deployment. Use [Stand-up order](00-stand-up-order.md), [Architecture](architecture.md), and [Security](security.md) for the selected transport.
