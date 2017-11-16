**Applications**<br>
This is a versatile algorithm which s can be used for any kind of grouping:<br>
* K means are used for common business cases<br>
* Behavioural segmentation<br>
  * Segmentation by purchase history<br>
  * Segment by activities on application, website or platform<br>
  *	Define personas based on interests<br>
  *	Create profile based on activity monitoring<br>
* Inventory categorisation<br>
  *	Group inventory by sales activity<br>
  *	Group inventory by manufacturing metrics<br>
* Detecting bots or anomalies<br>
  *	Separate valid activity groups from bots<br>
  *	Group valid activity to clean up outlier detection<br>
* Some other relevant applications are :<br>
* k-means clustering is rather easy to implement and apply even on large data sets, particularly when using heuristics such as Lloyd's algorithm<br>
**Vector quantization**<br>
![](https://upload.wikimedia.org/wikipedia/commons/8/82/Rosa_Gold_Glow_2_small_noblue.png)<br>
 Two-channel (for illustration purposes -- red and green only) color image.<br>
![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/3d/Rosa_Gold_Glow_2_small_noblue_color_space.png/608px-Rosa_Gold_Glow_2_small_noblue_color_space.png)<br>
k-means originates from signal processing, and still finds use in this domain. For example, in computer graphics, color quantization is the task of reducing the color palette of an image to a fixed number of colors k. The k-means algorithm can easily be used for this task and produces competitive results. A use case for this approach is image segmentation. Other uses of vector quantization include non-random sampling, as k-means can easily be used to choose k different but prototypical objects from a large data set for further analysis.<br>
**Cluster analysis**<br>
Cluster analysis However, the pure k-means algorithm is not very flexible, and as such is of limited use (except for when vector quantization as above is actually the desired use case!). In particular, the parameter k is known to be hard to choose (as discussed above) when not given by external constraints. Another limitation of the algorithm is that it cannot be used with arbitrary distance functions or on non-numerical data. For these use cases, many other algorithms have been developed since.<br>




