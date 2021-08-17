## 1. Materials and Methods

### 1.1 _Random Particle Generation_

Pseudo-random sample immunogold particles are generated for comparison purposes using Python `random.randint`, which creates a random float in the range `[0.0, 1.0)` and is itself based on the widely used deterministic "Mersenne Twister." Our code accepts the boundaries of a selected image mask and creates pseudo-random integer coordinates within the range, keeping the particles within the specified area where coordinates should be found. The implementation generates either a set X coordinates or an equivalent count to the real dataset by default.


### 1.2 _Nearest Neighbor Distance_

Nearest neighbor distance is found between gold particles by iterating through a list of coordinates, where each coordinate is an X, Y pairing representing the location of a gold particle within the Electron Microscopy image. For each coordinate pairing, we then iterate through the list a subsequent time to find the closest particle or nearest neighbor by comparing the Euclidian distance with the formula `d(p, q) = sqrt((q1-p1)^2 + (q2-p2)^2)` and determining which is the smallest. 


### 1.3 _Ward Hierarchical Clustering_

Gold particles are clustered into groups using a form of agglomerative clustering within the scikit-learn python package. We are using _ward_ linkage, which minimizes the variance of the clusters being merged. The _affinity_ or metric we're using to calculate linkage is Euclidian. There are two methods GoldInAndOut is capable of using to calculate clusters: pre-set number and distance threshold. By default and for most cases we use distance threshold, causing particles to be sorted into as many clusters as necessary based on if any part of the radius extending from the centroid of the particle overlaps with any other particle. We use the distance threshold as the radius used to determine cluster area. To determine if any part of the circle surrounding the centroid of the coordinate overlaps with other coordinates, thereby forming a cluster, we use twice the distance threshold as the radius for agglomerative clustering. Therefore if the centroid of any coordinate is within the radius equal to twice the distance threshold extending from another coordinate those coordinates are determined to belong within the same cluster.


### 1.4 _Nearest Neighbor Distance Between Clusters_

Finds the nearest neighbor distance between clusters. Our methodology for finding the nearest neighbor distance between clusters is very simply a combination of the previous two workflows. We find the centroid of each cluster by finding the summation of all X and Y coordinate values in the cluster and dividing by the size of the cluster. We then perform the same nearest neighbor distance analysis as before on all clusters that meet the set threshold for cluster size (by default, 3 particles are necessary to be considered a "cluster"). 


### 1.5 _Gold Rippler_

Separates spine masks as individual components, grows those components until they contain X gold particles, calculates Spine Correlated Particles Per P-face Area (SC3PA) (% of gold particles within spine masks) / (% of total area of p-face taken up by spine masks) between the main csv and a given lighthouse population.


### 1.6 _Starfish Nearest Neighbor Distance_

Finds the nearest neighbor distance between two different populations (the main csv and a separate lighthouse population). Using the 