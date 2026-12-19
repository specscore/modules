---
format: https://specscore.org/features-index-specification
---

# Features

Feature specifications for this project.

## Index

| Feature | Status | Description |
|---------|--------|-------------|
| [Module Registry and References](module-registry-and-references/README.md) | Approved | A standalone, product-agnostic module system. It registers named modules by path, treats each module as a pure namespace for items, and resolves module-qualified references of the form `module:item/path:field` to a concrete item location and an optional field. The `module` part is either a local registry key or an external `host/org/repo` coordinate (with an optional `@version` pin), so a reference can point at an item in another repository. Item location is delegated to a host-provided locator, so any consumer — DataTug entities, SpecScore features, ingitdb collections — shares the same registry, grammar, and resolution rules without coupling to one another. |

## Open Questions

None at this time.

---
*This document follows the https://specscore.org/features-index-specification*
