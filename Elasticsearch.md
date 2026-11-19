## GET
- All indices: `GET _cat/indices`
- All indices (sorted by name): `GET _cat/indices?s=index`
- All aliases: `GET _cat/aliases`
- All index templates: `GET /_template` or `GET /_index_template`
- Cluster stats (no of nodes etc.): `GET _cluster/stats`
- Mapping of an index: `GET <index>/_mapping`

## GET (search) 
- Asteriks search: `GET <index>/_search?track_total_hits=true } "query": { "match_all": { }}}`
- Match query (uses OR logic for multiword queries, this can be changed by setting: `"operator": "and"`): `GET books/_search{  "query": {"match": {      "author": "darwin"    }  }}`
- When OR or AND is too wide/strict, use `minimum_should_match` to define how many of the terms need to match: `GET books/_search{  "query": {    "match": {      "content": {        "query": "love peace understanding",        "minimum_should_match": 2      }    }  }}`
- Use `match_phrase` query when order of the words matter (optionally, use `slop` parameter to specify how far apart the words are allowed to be): `GET my_index/_search{  "query": {"match_phrase": {      "<field>": "<phrase>"    }  }}`
- Use `multi_match` when querying several fields (the best-scoring field is used in `_score`): `GET /_search
{

## Forcemerge
- force merge should only be called on an index after you have finished writing to it, 
  "query": {
    "multi_match" : {
      "query":    "Will Smith",
      "fields": [ "title", "*_name" ] 
    }
  }
}` 

## DELETE
- Delete an index: `DELETE /<index>` 

## Update mapping
1) Create a new index with the desired mapping
2) Re-index the data from your old index to the new index
3) Remove the old index

## Search in two fields
`GET /_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "<1st_field_name>": "value_1"
          }
        },
        {
          "match": {
            "<2nd_field_name>": "value_2"
          }
        }
      ]
    }
  }
}`

## Scripts
- Painless script - a simple, secure scripting language designed specifically for use with Elasticsearch
- Mustasche - a "logic-less" scripting language (no if/else, no for loops) used for search templates in Elasticsearch

## doc values 
- on-disk data structure, built at document index time, which makes sorting, aggregations and access to field values in scripts possible
- stores the same values as the _source but in a column-oriented fashion that is way more efficient for sorting and aggregation
- doc values are supported on almost all field types, with the notable exception of text and annotated_text fields.
- [numeric types](https://www.elastic.co/guide/en/elasticsearch/reference/current/number.html), [date types](https://www.elastic.co/guide/en/elasticsearch/reference/current/date.html), the [boolean type](https://www.elastic.co/guide/en/elasticsearch/reference/current/boolean.html), [ip type](https://www.elastic.co/guide/en/elasticsearch/reference/current/ip.html), [geo_point type](https://www.elastic.co/guide/en/elasticsearch/reference/current/geo-point.html) and the [keyword type](https://www.elastic.co/guide/en/elasticsearch/reference/current/keyword.html) can also be queried when they are not [indexed](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-index.html) but only have doc values enabled.
- query performance on doc values is much slower than on index structures
- however: good for fields that are rarely queried 
- all fields which support doc values have them enabled by default
- if you are sure that you don’t need to sort or aggregate on a field, or access the field value from a script, you can disable doc values in order to save disk space

## _source field
- contains the original JSON document body that was passed at index time
- The _source field itself is not indexed (and thus is not searchable), but it is stored so that it can be returned when executing fetch requests, like [get](https://www.elastic.co/guide/en/elasticsearch/reference/8.5/docs-get.html) or [search](https://www.elastic.co/guide/en/elasticsearch/reference/8.5/search-search.html).
- though very handy to have around, the source field takes up a significant amount of space on disk

## Query
- `function_score` query: allows you to modify the score of documents that are retrieved by a query. This can be useful if, for example, a score function is computationally expensive and it is sufficient to compute the score on a filtered set of documents.
- `match` query: Returns documents that match a provided text, number, date or boolean value. The provided text is analyzed before matching.
- `multi-match` query: Builds on the match query to allow multi-field queries.
- `best_fields` (`multi-match` type): is most useful when you are searching for multiple words best found in the same field.<br> 
- `cross_fields` (`multi-match` type): useful with structured documents where multiple fields should match. For instance, when querying the first_name and last_name fields for “Will Smith”, the best match is likely to have “Will” in one field and “Smith” in the other. (To get around not having to use this query type, you could index the full name in a single field.)
- `query_string` - for complex seaches with strict syntax, including wildcard characters, searches across multiple fields, etc. versatile but strict and returns an error if the query string includes any invalid syntax, hence not recommended for search boxes.
- `simple_query_string` - more limited syntax than the `query_string` query, but does not return errors for invalid syntax. instead, it ignores invalid parts of the query string. 