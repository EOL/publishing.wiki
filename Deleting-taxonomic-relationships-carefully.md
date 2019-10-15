1. check that Katja's child ids resolve.
2. check that Katja's parent ids resolve.
3. check that Katja's relationships exist.
4. delete the relationships.

```
1.

python3 doc/cypher.py --format csv --server https://eol.org/ --tokenfile production-admin.token --query \
'LOAD CSV WITH HEADERS FROM "http://varela.csail.mit.edu/~jar/tmp/katja-delete-list.csv"
  AS row
  OPTIONAL MATCH (child:Page {page_id: toInteger(row.page_id)})
  WITH row, child
  WHERE child IS NULL
  RETURN row.page_id
  LIMIT 50'

No unresolved child ids.

2.

python3 doc/cypher.py --format csv --server https://eol.org/ --tokenfile production-admin.token --query \
'LOAD CSV WITH HEADERS FROM "http://varela.csail.mit.edu/~jar/tmp/katja-delete-list.csv"
  AS row
  OPTIONAL MATCH (parent:Page {page_id: toInteger(row.delete_parent)})
  WITH row, parent
  WHERE parent IS NULL
  RETURN row.delete_parent
  LIMIT 50'

No unresolved parent ids.

3.

python3 doc/cypher.py --format csv --server https://eol.org/ --tokenfile production-admin.token --query \
'LOAD CSV WITH HEADERS FROM "http://varela.csail.mit.edu/~jar/tmp/katja-delete-list.csv"
  AS row
  MATCH (child:Page {page_id: toInteger(row.page_id)})
  MATCH (parent:Page {page_id: toInteger(row.delete_parent)})
  OPTIONAL MATCH (child)-[link:parent]->(parent)
  WITH child, parent, link
  WHERE link IS NULL
  RETURN child.page_id, parent.page_id
  LIMIT 50'

No results - which is as it should be.

4a. count the relationships to be deleted

python3 doc/cypher.py --format csv --server https://eol.org/ --tokenfile production-admin.token --query \
'LOAD CSV WITH HEADERS FROM "http://varela.csail.mit.edu/~jar/tmp/katja-delete-list.csv"
  AS row
  MATCH (child:Page {page_id: toInteger(row.page_id)})
  MATCH (parent:Page {page_id: toInteger(row.delete_parent)})
  MATCH (child)-[link:parent]->(parent)
  WITH child, parent, link
  RETURN COUNT(*)
  LIMIT 50'

65678

4b. delete them

python3 doc/cypher.py --format csv --server https://eol.org/ --tokenfile production-admin.token --query \
'LOAD CSV WITH HEADERS FROM "http://varela.csail.mit.edu/~jar/tmp/katja-delete-list.csv"
  AS row
  MATCH (child:Page {page_id: toInteger(row.page_id)})
  MATCH (parent:Page {page_id: toInteger(row.delete_parent)})
  MATCH (child)-[link:parent]->(parent)
  WITH link
  DELETE link
  RETURN COUNT(*)
  LIMIT 50'
```