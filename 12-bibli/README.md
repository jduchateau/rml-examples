# 12 bibli

Analyse the mapping to understand what it does and fix it.

In the data, look for 
- IRI that are encoded due to multiple names or special characters,
- professional email are not correct,
- invalid `bibli:datePublished` (`xsd:gYear`) format in `books.csv` flagged against `bibli-ontology.ttl`,
- wrong-class predicate `bibli:addressLocality` used on `bibli:Book` instead of `bibli:Library` (flagged against `bibli-ontology.ttl`).