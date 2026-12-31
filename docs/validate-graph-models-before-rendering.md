# Validate graph models before rendering

## Check vertex identity

Create two vertices with identical labels and distinct IDs in a scratch model.

Trace each incident edge by ID. Renaming a label should not redirect a connection.

## Identify dangling endpoints

Remove one vertex from a copy of a three-node path while retaining its edges.

List every edge whose source or target no longer exists before investigating layout.

## Preserve arrow direction

Model a single directed edge from A to B and inspect both the preview and explanation.

The arrowhead belongs at B. The narration should describe the same direction.

## Trace an isolated vertex

Add a disconnected node to a connected example.

Check that it remains visible and is not accidentally counted as reachable from the original component.

## Reconcile step state

Advance a traversal by one step and record its frontier, visited set and highlighted node.

Moving back should restore all three values together. A changed label alone is insufficient.
