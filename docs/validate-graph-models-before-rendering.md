# Validate graph models before rendering

## Check vertex identity

Create two vertices with identical labels and distinct IDs in a scratch model.

Trace each incident edge by ID. Renaming a label should not redirect a connection.

## Identify dangling endpoints

Remove one vertex from a copy of a three-node path while retaining its edges.

List every edge whose source or target no longer exists before investigating layout.
