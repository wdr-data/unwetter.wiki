#RegionAlgorithms
This section provides detailed information about the algorithm we use, to find the best match of given `WARNCELLIDs` by event to a local region.
Basically speaking, we look for the best fit within a set of given regions.

### Best Match Algorithm
Here has the algorithm to be written



### Regions
Regions are picked by an author with common knowledge. You'll find these collected in `config.regions.yml`. Following, we present an example of two regions:
```
---
Ruhrgebiet:
  districts:
    - Stadt Düsseldorf
    - Kreis Mettmann
    - Stadt Mülheim an der Ruhr
    - Stadt Duisburg
    - Stadt Oberhausen
    - Stadt Bottrop
    - Stadt Essen
    - Stadt Gelsenkirchen
    - Stadt Herne
    - Stadt Bochum
    - Ennepe-Ruhr-Kreis
    - Stadt Wuppertal

Köln-Bonn:
  districts:
    - Stadt Köln
    - Rhein-Erft-Kreis
    - Rhein-Sieg-Kreis
    - Bundesstadt Bonn
    - Rheinisch-Bergischer Kreis

```
