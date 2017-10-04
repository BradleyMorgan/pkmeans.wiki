
 pkmeans Parallel K-Means Algorithm Implementation
 initial code by Bradley Morgan
 October 2017

 The k-means clustering algorithm is used to 
 perform grouping of data points based on their
 proximity to a randomly chosen centroid

 Algorithm Steps
 1. Read in all data elements into i 
 2. Randomly select k centroids
 3. Find the closest centroid for each data element
 4. Recalculate the centroid point 
 5. Recalculate the closest centroid for each data element
 6. Stop when no elements are changed

Compiling:

Without MPI:

gcc kmeans.c -o kmeans -lm

With MPI:

mpicc pkmeans.c -o kmeans

Usage

kmeans <input_file> <number_of_centroids>


