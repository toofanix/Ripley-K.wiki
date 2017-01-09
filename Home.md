Welcome to the Ripley_k wiki!
This script is used for the calculating the Ripley K values of the all the points that are localized from a super-resolution experiment.
The X and Y coordinates in the dataset are used to calculate the Ripley K value. The clusters are determined based on this values.

Here is how the data looks before Ripley K analysis:
![Before Ripley K](https://github.com/toofanix/Ripley_k/blob/master/Before_ripley_k.png)

Ripley K gives a weight to each point based on the local density of points. Based on these weight noise can be removed from the data. here is the data after Ripley K analysis:
![After Ripley K](https://github.com/toofanix/Ripley_k/blob/master/After_ripley_k.png)

The remaining data is then searched for clusters using the cluster_selection.m script. Here are examples of some of the clusters detected


