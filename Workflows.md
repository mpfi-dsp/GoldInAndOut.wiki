## Random particle generation

We are generating pseudo-random sample immunogold particles using the python `random.randint` function, which creates a random float (AKA double, decimal) in the range `[0.0, 1.0)` and is itself based on the widely used deterministic "Mersenne Twister." Our code takes in the boundaries of the image mask (which keeps the random particles within the specified area where coordinates should be found), and creates pseudo-random integer coordinates inside the range. 

For more info: https://www.cryptologie.net/article/331/how-does-the-mersennes-twister-work/ 


## Nearest Neighbor Distance

We are finding the nearest neighbor distance using primarily the below function:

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

