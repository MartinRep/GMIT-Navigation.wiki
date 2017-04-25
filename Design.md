
# Data storage
In search of a suitable database, the layout of rooms in GMIT buildings has been taken into consideration as well as their retriever. Graph base database is the best candidate for its better support for a connection between data (relationships), or those implicit connections indicated via foreign-keys in the traditional relational databases. As each node in the graph database model contains a list of relationship records that represent its relationships to other nodes. In this case rooms, corridors and stairways can be represented as nodes. Entry points can be represented as nodes as well. In a graph database, each record has to be examined individually during a query in order to determine the structure of the data in compare to a relational database where data is stored in tables with predetermined columns of certain types and many rows of the same type of information. In this case, corridors would be represented as tables and rooms stored in the rows of an appropriate table, but searching through this kind of data structure would be taxing on resources as whole tables would have to be loaded in compare to a graph-based database. These are much faster than relational databases for connected data. A consequence of this is that query latency in a graph database is proportional to how much of the graph you choose to explore in a query, and is not proportional to the amount of data stored.

# Database structure


# Ionic app structure

## Google maps


