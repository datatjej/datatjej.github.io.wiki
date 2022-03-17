## GET
- Mapping of index: `GET <index>/_mapping`
- Asteriks search: `GET <index>/_search?track_total_hits=true } "query": { "match_all": { }}}`

## Update mapping
1) Create a new index with the desired mapping
2) Re-index the data from your old index to the new index
3) Remove the old index