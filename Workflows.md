## Random Particle Generation

Creates a set of random gold particles for comparison against the real data. Can generate either a set X coordinates or as many as are in the real csv by default. We are generating pseudo-random sample immunogold particles using the python `random.randint` function, which creates a random float (AKA double, decimal) in the range `[0.0, 1.0)` and is itself based on the widely used deterministic "Mersenne Twister." Our code takes in the boundaries of the image mask (which keeps the random particles within the specified area where coordinates should be found), and creates pseudo-random integer coordinates inside the range. 

For more info: https://www.cryptologie.net/article/331/how-does-the-mersennes-twister-work/ 


## Nearest Neighbor Distance

Finds the nearest neighbor distance between gold particles. We are finding the nearest neighbor distance using primarily the below function:

```python
        def nnd(coords):
            nnd_list = []
            for z in range(len(coords)):
                pb.update_progress(z)
                closest_d = LARGE_START_DIST
                # og coord (x, y), closest coord (x, y), distance
                nnd_obj = [(0, 0), (0, 0), 0]
                p_if = (coord_list[z][1], coords[z][0])
                p_if_y, p_if_x = p_if
                nnd_obj[0] = p_if
                for j in range(0, len(coord_list)):
                    p_jf = (coord_list[j][1]), coords[j][0])
                    if z is not j and p_if is not p_jf:
                        p_jf_y, p_jf_x = p_jf
                        dist = math.sqrt(((p_jf_y - p_if_y) ** 2) + ((p_jf_x - p_if_x) ** 2))
                        if dist < closest_d and dist != 0:
                            closest_d = round(dist, 3)
                            nnd_obj[1], nnd_obj[2] = p_jf, closest_d 
                nnd_list.append(nnd_obj)
            return nnd_list
```
Broken down, we are iterating through the list of coordinates (where each coordinate is an X, Y pairing representing the location of a gold particle). For each coordinate, we then iterate through the list again to find the closest particle (the nearest neighbor) by comparing the Euclidian distance and determining which is the smallest. 


## Ward Hierarchical Clustering

Clusters gold particles into groups. The primary clustering implementation we are using is a form of agglomerative clustering within the "sci-kit learn" python package. We are using "ward" linkage, which minimizes the variance of the clusters being merged. The "affinity" or metric we're using to calculate said linkage is again Euclidian. There are two ways GoldInAndOut can calculate clusters: set number and distance threshold. By default and for most cases we use distance threshold, which means particles are sorted into as many clusters as necessary based on if any part of the radius extending from the centroid of the particle overlaps with any other particle. We use the distance threshold as the radius used to determine cluster area. To determine if any part of the circle surrounding the centroid of the coordinate overlaps with other coordinates (thereby forming a cluster), we use twice the distance threshold as the radius for agglomerative clustering. This can be simplified to say that if the centroid of any coordinate is within the radius equal to twice the distance threshold extending from another coordinate, then those coordinates belong to the same cluster.


## Nearest Neighbor Distance Between Clusters

Finds the nearest neighbor distance between clusters. Our methodology for finding the nearest neighbor distance between clusters is very simply a combination of the previous two workflows. We find the centroid of each cluster by finding the summation of all X and Y coordinate values in the cluster and dividing by the size of the cluster. We then perform the same nearest neighbor distance analysis as before on all clusters that meet the set threshold for cluster size (by default, 3 particles are necessary to be considered a "cluster"). 


## Gold Rippler 

Separates spine masks as individual components, grows those components until they contain X gold particles, calculates Spine Correlated Particles Per P-face Area (SC3PA) (% of gold particles within spine masks) / (% of total area of p-face taken up by spine masks) between the main csv and a given lighthouse population.


## Starfish Nearest Neighbor Distance

Finds the nearest neighbor distance between two different populations (the main csv and a separate lighthouse population). Using the 