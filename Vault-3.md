Objected-Oriented Wrap:

- Not 1:1 with C-API, but its not very cumbersome. (Uses V2, V1)
- All Vulkan derived objects keep a reference (pointer) to the components used for its management (lots of cross-referencing). (AppInstance, Physical/Logical Device, Allocator, etc). They do not retain information on dynamic data associated with them or their associated infos.
- Objects design directly reflects immediate interpretation from specification, not aimed towards a specific workload.

Namespace: V3
