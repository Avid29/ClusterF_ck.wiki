## The Algorithm

K-Means is a centroid-based cluster analysis algorithm. K-Means works by defining an initial set of arbitrary clusters then shifting points between them until convergence. The number of clusters is the argument, `k`. When shifting points, K-Means will shift every point so that it is in the nearest cluster. Once every point is in its nearest cluster, the points have reached convergence. Something to note is that the centroid of the cluster will change as points are added or removed, which is why multiple iterations are required.

## Sample Usage
The code below will use KMeans to cluster the points `{0, 1, 8, 10, 12, 22, 24}` where `k = 3`.

```cs
using ClusterF_ck.Shapes;

// Make an alias "KM" for the static class KMeans, which contains the KMeans clustering methods.
using KM = ClusterF_ck.KMeans.KMeans;

int k = 3;
double[] points = new double[] {0, 1, 8, 10, 12, 22, 24};
KMeansCluster<double, DoubleShape>[] clusters = KM.Cluster<double, DoubleShape>(points, k);
```

The value of `clusters` will be 3 clusters containing the points `{0, 1}`, `{8, 10, 12}`, and `{22, 24}`. 

The namespace `ClusterF_ck.Shapes` is included because it contains a collection of `ISpace<T>` implementations that can be used to compare points. Currently, it only contains definitions of Euclidean space for `float`, `double`, `Vector2`, `Vector3`, and `Vector4`. If you want to cluster over a different type or in a Non-Euclidean space, you can always define your own `ISpace<T>`.

<sub>[Read more about Spaces](Spaces)</sub> 
