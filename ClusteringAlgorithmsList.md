### Algorithms

| Name                       | Type           | Implemented |
|----------------------------|----------------|-------------|
| [K-Means](KMeans)          | Centroid Based | Yes         |
| [MeanShift](MeanShift)     | Centroid Based | Yes         |
| [DBSCAN](DBSCAN)           | Density Based  | Yes         |
| [STING](STING)             | Grid Based     | No          |
| [CLIQUE](CLIQUE)           | Grid Based     | No          |
| [OPTICS](OPTICS)           | Density Based  | No          |
| [BIRCH](BIRCH)             | Hierarchical   | No          |

### Expanded Algorithms

| Name                       | Type           | Implemented | Based On              |
|----------------------------|----------------|-------------|-----------------------|
| [MeanShift++](MeanShift++) | Centroid Based | No          | [MeanShift](MeanShift)|

### Utilities

| Name                                        | Implemented |
|---------------------------------------------|-------------|
| [Connected Components](ConnectedComponents) | Yes*        |

*Connected Components is available by running DBSCAN where `minPoints = 1`  