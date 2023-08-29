### Algorithms

| Name                                         | Type           |
|----------------------------------------------|----------------|
| [K-Means](KMeans)                            | Centroid Based |
| [MeanShift](MeanShift)                       | Centroid Based |
| [DBSCAN](DBSCAN)                             | Density Based  |
| [Connected Components](ConnectedComponents)  | Density Based* |

*Connected Components is available by running DBSCAN where `minPoints = 1`. Connected Components is similar to, but not exactly density based. [Read More](ConnectedComponents).


### Known Missing Algorithms

| Name                                         | Type           |
|----------------------------------------------|----------------|
| [MeanShift++](MeanShift++)                   | Centroid Based |
| [STING](STING)                               | Grid Based     |
| [CLIQUE](CLIQUE)                             | Grid Based     |
| [OPTICS](OPTICS)                             | Density Based  |
| [BIRCH](BIRCH)                               | Hierarchical   |
