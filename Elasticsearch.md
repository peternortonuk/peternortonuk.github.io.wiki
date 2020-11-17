# Query DSL (Domain Specific Language)
based on JSON to define queries like an AST (Abstract Syntax Tree) of queries, consisting of two types of clauses:
* **Leaf** query clauses: look for a particular value in a particular field, such as the [match](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/query-dsl-match-query.html), [term](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/query-dsl-term-query.html) or [range](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/query-dsl-range-query.html) queries  
* **Compound** query clauses: wrap other leaf or compound queries and are used to combine multiple queries in a logical fashion  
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
select-distinct  
[https://discuss.elastic.co/t/search-distinct-field/92423](https://discuss.elastic.co/t/search-distinct-field/92423)