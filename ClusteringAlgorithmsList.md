### Algorithms

| Name                                         | Type           |
|----------------------------------------------|----------------|
| [K-Means](KMeans)                            | Centroid Based |
| [MeanShift](MeanShift)                       | Centroid Based |
| [DBSCAN](DBSCAN)                             | Density Based  |
| [Connected Components](ConnectedComponents)  | Density Based* |

*Connected Components is available by running DBSCAN where `minPoints = 1`. Connected Components is similar to but not exactly a density based method. [Read More](ConnectedComponents).


### Known Missing Algorithms

| Name                                         | Type           |
|----------------------------------------------|----------------|
| [STING](STING)                               | Grid Based     |
| [CLIQUE](CLIQUE)                             | Grid Based     |
| [OPTICS](OPTICS)                             | Density Based  |
| [BIRCH](BIRCH)                               | Hierarchical   |
| [MeanShift++](MeanShift++)                   | Centroid Based |
