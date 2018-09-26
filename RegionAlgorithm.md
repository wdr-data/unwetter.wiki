#RegionAlgorithms
This section provides detailed information about the algorithm we use, to find the best match of given `WARNCELLIDs` by event to a local region.
Basically speaking, we look for the best fit within a set of given regions.

### Best Match Algorithm
Here has the algorithm to be written



### Regions
Regions are picked by an author with common knowledge. You'll find these collected in `config.regions.yml`. Following, we present an example of two regions:
```
---
Sauerland:
  grammar:
    gender: das
    genitive: Sauerlandes
  districts:
    - Kreis Soest
    - Hochsauerlandkreis
    - Märkischer Kreis
    - Kreis Olpe

```
