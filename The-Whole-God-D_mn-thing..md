# The Whole God D_mn thing.

In this wiki page I will explain the whole god d_mn thing.

## What is cluster analysis and why should I give a sh_t?

Cluster analysis is the process of grouping objects by similarities. "But what makes two object similar", I hear you ask. Ah, I respond. That's the b_tch of it, there's no single answer that always works. At least not that anybody has found yet <sub>(If you have any ideas hit me up)</sub>. Instead, you're going to have to think about your problem, consider what properties you care about, quantify them, and select an algorithm that serves your purpose best. I'm so sorry. 

In my opinion, cluster analysis libraries are about to become extremely popular because of Machine Learning. A fundamental component of ML is grouping similar nodes/memories and determining what makes a node/memory similar to another. That's Cluster Analysis, baby. The year is 2023 <sub>(as of writing)</sub>. Everyone and their grandma is solving every problem with ML/LLMs (large language models), whether or not they should be. Given that, the very least they can do is have someone else do their clustering for them. You wouldn't write your own sorting, would you? You suck at sorting. And what is cluster analysis if not sorting with extra steps. Sorting in N-dimensions, then grouping the sorted objects. That sounds hard. Let me do it for you. <br/><sub>(If anything goes wrong let me know so I can fix it, and I'll even throw in a full refund)</sub>.

## I'm still confused. How do the algorithms serve different purposes?

Of course you are. That's okay, I can keep talking.

There are 4 main different types of algorithms.

- Centroid Based
- Density Based
- Grid Based
- Hierarchical

Clustering Algorithms generally fit into these categories and which category an algorithm belongs to influences how it treats these similarities. That said, please don't get mad when they don't fit into a precise category. They often won't.

### Centroid Based

Points grouped by a centroid-based clustering algorithm are a similar distance from their cluster's centroid.

In the image below the diamonds indicate points and the circles indicate centroids. The white barriers show the cut offs between the areas of each cluster, then said area is filled with that cluster's color.<br/>
<img width="512" alt="Centroid Clusters" src="https://github.com/Avid29/ClusterF_ck/assets/9384045/12ea71f8-4b5c-4ea3-bc2c-4e791a3e4555">

### Density Based

### Grid Based

### Hierarchical

### Distribution Based Clustering <sub>(The 5th one that I lied to you about)</sub>

Distribution Based clusters have a centroid, and then have a kernel/distribution around them describing the likely density of points belonging to that cluster has they get further from the centroid. Some will say this constitutes another category. That's cool. But, in my opinion this is a sub-category of centroid based clustering that takes little sparkles of inspiration from density based clustering, and this is my wiki. So it will not be joining the big 4.

## How do I calculate the centroid, is that even possible? (Space!!!)

You probably didn't actually ask this one, because you made a very reasonable assumption. You assumed that space is Euclidean. Quick refresher, in Euclidean space the distance between two points can be calculated using the Pythagorean distance formula. As a result, in Euclidean space the centroid can be calculated by taking the average of each point, handling each dimension separately <sub>(see below)</sub>. 

```
2D Euclidean Centroid calculation example

Points: {(4,8), (2,5), (3,2)}

Centroid X = (4 + 2 + 3)/3
           = 3

Centroid Y = (8 + 5 + 2)/3
           = 5

Centroid   = (3,5)
```

Back tracking a bit, here's a distance formula sample. For verbosity.

```
3D Euclidean Distance calculation example

A = (8,1)
B = (2,9)

  A-B   = (8-2, 1-9)
        = (6,-8)

||A-B|| = sqrt(6^2 + (-8)^2)
        = sqrt(36 + 64)
        = sqrt(100)
        = 10
```
### Non-Euclidean space




## I don't like this. Can I just use a library?

My friend, you have come to the right place. ClusterF_ck has it all<sup>[[citation needed]](https://github.com/Avid29/ClusterF_ck/wiki/ClusteringAlgorithmsList#known-missing-algorithms)</sup>. ClusterF_ck is also bug free!<sup>[[citation needed]](https://github.com/Avid29/ClusterF_ck/issues?q=is%3Aopen+is%3Aissue+label%3Abug)</sup>, so that's good.