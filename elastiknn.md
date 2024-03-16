## Concepts
- `Fuzzy hashing`: Also known as similarity hashing, is a technique for detecting data that is similar, but not exactly the same, as other data.
- `MinHash` - A technique for quickly estimating how similar two sets are. The scheme was invented by Andrei Broder (1997) and initially used in the AltaVista search engine to detect duplicate web pages and eliminate them from search results.
- `Hash function`: A hash function is any function that can be used to map data of arbitrary size to fixed-size value.
- `Jaccard similarity coefficient`: A statistic used for gauging the similarity and diversity of sample sets.

## Models
- `lsh` (*locality-sensitive hashing*): A fuzzy hashing technique that hashes similar input items into the same "buckets" with high probability. Since similar items end up in the same buckets, this technique can be used for data clustering and nearest neighbor search. LSH models differ based on the similarity function they approximate, but they all share the same interface: take a vector as input and produce a set of hashes as output. 

Steps:
1. Hash the query vector.
2. Find the indexed vectors having the most hashes in common with the query vector. These are typically called the candidates.
3. Re-rank them by computing exact similarity of the query vector vs. each candidate.
4. Return the top re-ranked candidates.



## Parameters
- `candidates`: Controls the number of exact similarity computations. The number of candidates is generally larger than the number of results that will be returned, but much smaller than the total index. For example, to find 10 results from an index of 1 million vectors, we might reasonably find and re-rank 1000 candidates. Obviously, as the number of candidates increases, the results improve at the cost of query time.
- `L`: The number of hash tables. Generally, increasing this value increases recall.
- `k`: The number of hash functions combined to form a single hash value. Generally, increasing this value increases precision.

## Similarity functions
- `L1`
- `L2`
- `Cosine`
- `Jaccard`
- `Hamming`