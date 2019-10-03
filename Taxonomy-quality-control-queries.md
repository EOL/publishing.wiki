## Find taxon pages with more than one parent

```
MATCH (origin:Page)-[r:parent]->(mom:Page)
with origin, count(mom) as cnt
where cnt > 1
RETURN origin.canonical, origin.page_id, cnt
LIMIT 1000;
```