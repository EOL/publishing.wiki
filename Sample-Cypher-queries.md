This page is deprecated.  See [the documentation in the repository's doc directory](../blob/master/doc/query-examples.md).

----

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

All properties and links of the Traits for a given taxon (page id 328598 in this case):

    python doc/cypher.py --tokenfile beta.token --query \
    "MATCH (t:Trait)<-[:trait]-(p:Page {page_id: 328598}),
          (t)-[:supplier]->(r:Resource),
          (t)-[:predicate]->(pred:Term)
    OPTIONAL MATCH (t)-[:object_term]->(obj:Term)
    OPTIONAL MATCH (t)-[:normal_units_term]->(nunits:Term)
    OPTIONAL MATCH (t)-[:units_term]->(units:Term)
    OPTIONAL MATCH (lit:Term) WHERE lit.uri = t.literal
    OPTIONAL MATCH (t)-[:statistical_method_term]->(method:Term)
    OPTIONAL MATCH (t)-[:sex_term]->(sex:Term)
    OPTIONAL MATCH (t)-[:lifestage_term]->(lifestage:Term)
    RETURN r.resource_id, t.eol_pk, t.resource_pk, t.source, p.page_id,
           t.scientific_name, pred.uri, pred.name, 
           t.object_page_id, obj.uri, obj.name, 
           t.normal_measurement, nunits.uri, nunits.name,
           t.measurement, units.uri, units.name,
           t.literal, lit.name,
           t.statistical_method, method.uri, method.name,
           sex.uri, sex.name,
           lifestage.uri, lifestage.name
    LIMIT 10"

If you remove the `LIMIT`, you get 722 Trait nodes.

It looks as if bash does not require backslashes to continue long lines.  Another way to submit long queries is to put the query in a file (say, `query.cql`):

   python doc/cypher.py --tokenfile beta.token --query "`cat query.cql`"