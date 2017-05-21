1. Hub loads the jsonapi middleware [as a plugin][jsonapi-plugin].
2. jsonapi parses the query string with [qs][qs]
3. jsonapi [invokes the searcher][searcher-call] with the following:
```js
{
  filter: query.filter,
  sort: query.sort,
  page: query.page,
  queryString: query.q
}
```
4. Any searcher could perform the search given those arguments, but the final searcher is [the elasticsearch one][elasticsearch-searcher].
5. For the elasticsearch searcher, you can filter documents to match with `filter` props, or search across all fields with `q`. Check [the elasticsearch.js` docs][ejs-docs] and familiarize yourself with [the elasticsearch DSL][e-dsl]. You may want to get familiar with elasticsearch as a whole (see [the guides][e-guide]).
6. (Add an example API query here)



[jsonapi-plugin]: https://github.com/cardstack/cardstack/commit/c330accb4cb43d61cbda1cd09aa772650eb223d3
[qs]: https://github.com/ljharb/qs
[searcher-call]: https://github.com/cardstack/cardstack/blob/ef9b5d7b955cef7ea1a048e40da1e50b6dba8792/packages/jsonapi/middleware.js#L146
[elasticsearch-searcher]: https://github.com/cardstack/cardstack/blob/ef9b5d7b955cef7ea1a048e40da1e50b6dba8792/packages/elasticsearch/searcher.js#L38
[ejs-docs]: https://www.elastic.co/guide/en/elasticsearch/client/javascript-api/current/quick-start.html#_elasticsearch_query_dsl
[e-dsl]: https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl.html
[e-guide]: https://www.elastic.co/guide/en/elasticsearch/reference/5.0/_basic_concepts.html