# Topological Naming

Persistent references use owner feature ID plus `TopologicalReference` and signatures rather than raw `TopoDS_Shape`, container position, or transient AIS order. Resolution after recompute can fail explicitly if topology disappeared.
