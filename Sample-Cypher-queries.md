Here are some queries to be used with the https://beta.eol.org/service/cypher meta-service, for experimentation.  Feel free to add your own.

The plan is eventually to turn off the Cypher service, replacing it with multiple services, each with its own query or queries.

# Show the descendants of a taxon (given by page id)

    python doc/cypher.py --tokenfile beta.token --query \
    "MATCH (descendant:Page {page_id: 328598})-[:parent*]->(ancestor:Page) \
     OPTIONAL MATCH (ancestor)-[:parent]->(parent_of_ancestor:Page) \
     RETURN ancestor.page_id, parent_of_ancestor.page_id"

328598 is _Procyon lotor_, of course (did you need to ask?).  I've included the parent of each ancestor in the result to make it easier to trace the lineage to the root. The root is the node whose parent is null.  The order of the results is not something you can depend on.  Result:

    {
      "columns": [
        "ancestor.page_id", 
        "parent_of_ancestor.page_id"
      ], 
      "data": [
        [
          18666, 
          7665
        ], 
        [
          7665, 
          46559118
        ], 
        [
          46559118, 
          7662
        ], 
        [
          7662, 
          null
        ]
      ]
    }

# Show trait nodes

TBD