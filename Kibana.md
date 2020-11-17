# Query DSL (Domain Specific Language)
based on JSON to define queries like an AST (Abstract Syntax Tree) of queries, consisting of two types of clauses:
* Leaf query clauses
* Compound query clauses  

[[https://www.elastic.co/guide/en/elasticsearch/reference/7.10/query-dsl.html]]
# 
# Filter
  
"Does this document match this query clause?" The answer is a simple Yes or No — no scores are calculated.  
[[https://www.elastic.co/guide/en/elasticsearch/reference/7.10/query-filter-context.html]]
# 
# Query
  
"How well does this document match this query clause?" The query clause calculates a relevance score  
[[https://www.elastic.co/guide/en/elasticsearch/reference/7.10/query-filter-context.html]]
# 
# Visualisations
## select-distinct
[https://discuss.elastic.co/t/search-distinct-field/92423](https://discuss.elastic.co/t/search-distinct-field/92423)