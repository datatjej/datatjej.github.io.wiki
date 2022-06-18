## GET
- All indices: `GET _cat/indices`
- All aliases:   
- Mapping of index: `GET <index>/_mapping`
- Asteriks search: `GET <index>/_search?track_total_hits=true } "query": { "match_all": { }}}`
- Match query (uses OR logic for multiword queries, this can be changed by setting: `"operator": "and"`): `GET books/_search{  "query": {"match": {      "author": "darwin"    }  }}`
- When OR or AND is too wide/strict, use `minimum_should_match` to define how many of the terms need to match: `GET books/_search{  "query": {    "match": {      "content": {        "query": "love peace understanding",        "minimum_should_match": 2      }    }  }}`
- Use `match_phrase` query when order of the words matter: `GET my_index/_search{  "query": {"match_phrase": {      "<field>": "<phrase>"    }  }}`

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
