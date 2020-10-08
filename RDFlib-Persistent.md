## Using RDFlib with a Persistent Backend

One of the disadvantages of trying to use RDFlib with a very large
graph is that memory usage can become prohibitively large for a normal
laptop/workstation. One way around this is to use a persistent on-disk
store so that it's not necessary to load the entire graph into memory
every time you want to use it. Fortunately, RDFlib provides facilities
to do this. The following code provides a minimum viable implementation:

```python3
import rdflib
# The persistent store requires an identifier
graph_id = rdflib.URIRef(identifier)
# Open the graph with the "Sleepycat" Berkeley DB Backend
graph = rdflib.Graph("Sleepycat", identifier=graph_id)
# Open the graph and create it if it doesn't exist
graph.open(uri, create=True)
# Parse the graph at 'graph_path', typically XML formatted
# This could take many hours if the graph is large
graph.parse(graph_path)
# Close the graph to free resources. Mostly unneccessary due
# to the small overhead of the on-disk store
graph.close()
```

While the above code is usable for simple use cases, it may be better
to use a slightly more complex implementation if the graph is going to
be used repeatedly in different places. The following code is
functionally identical to the above example, except for that it wraps
all functionality in a context manager so that the graph can be used
as `with open_persistent_graph(uri, identifier) as owl_graph:`, which
will automatically open the graph when entering that scope and close
it when exiting that scope.

```python3
from contextlib import contextmanager
import rdflib


@contextmanager
def open_persistent_graph(uri, identifier, graph_path=None):
    """Provides a context manager for working with an OWL graph while also
    automatically closing it afterward. URI is the location of the
    graph store directory and IDENTIFIER is the name of the graph
    within that store. Optional argument GRAPH_PATH specifies an
    appropriately formatted RDF file to import when opening the graph.

    """
    try:
        # Only force create if a path is provided
        create_graph = bool(graph_path)
        # Open and load the on-disk store
        graph_id = rdflib.URIRef(identifier)
        graph = rdflib.Graph("Sleepycat", identifier=graph_id)
        graph.open(uri, create=create_graph)
        # Parse the file at GRAPH_PATH if set
        if graph_path:
            graph.parse(graph_path)
        yield graph
    finally:
        graph.close()
```

## A note on Berkeley DB versions

When using the persistent backend, RDFlib uses the Berkeley embedded
database, which can cause some issues if you are trying to work
between machines that have different versions of the database (e.g. a
compute system with an old version and a workstation with an up to
date version). If the DB is encountering errors indicating that it
cannot be opened due to a version issue, you can typically fix this by
going to the DB directory and running the following commands:

```sh
cd $DB_DIRECTORY # You need to be in the DB directory
db_checkpoint -1 # Make a checkpoint just in case
db_recover
db_upgrade -v namespace prefix contexts c\^o\^s\^p\^ c\^p\^o\^s\^ c\^s\^p\^o\^
```

This series of commands makes a checkpoint, runs the recovery command
to fix some issues causing incompatibility with the current version,
and then upgrades the database files. The recovery command is needed
because if the version incompatibility is significant enough the
upgrade command will not even be able to open the database to perform
the upgrade.
