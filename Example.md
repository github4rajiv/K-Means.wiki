**Example problem with the solution** <br>As a simple illustration of a k-means algorithm, consider the following data set consisting of the scores of two variables on each of seven individuals:<br>
<table style="width:100%">
  <tr>
    <th>Subject</th>
    <th>A</th> 
    <th>B</th>
  </tr>
  <tr>
    <td>1</td>
    <td>1.0</td> 
    <td>1.0</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td> 
    <td>2.0</td>
  </tr>
 <tr>
    <td>3</td>
    <td>3.0</td> 
    <td>4.0</td>
  </tr>
 <tr>
    <td>4</td>
    <td>5.0</td> 
    <td>7.0</td>
  </tr>
 <tr>
    <td>5</td>
    <td>3.5</td> 
    <td>5.0</td>
  </tr>
 <tr>
    <td>5</td>
    <td>4.5</td> 
    <td>5.0</td>
  </tr>
 <tr>
    <td>7</td>
    <td>3.5</td> 
    <td>4.5</td>
  </tr>
</table><br>
This data set is to be grouped into two clusters.  As a first step in finding a sensible initial partition, let the A & B values of the two individuals furthest apart (using the Euclidean distance measure), define the initial cluster means, giving:<br>
<table style="width:100%">
  <tr>
    <th></th>
    <th>Individual</th> 
    <th>Mean vector (Centroid)</th>
  </tr>
  <tr>
    <td>Group 1</td>
    <td>1</td> 
    <td>(1.0,1.0)</td>
  </tr>
 <tr>
    <td>Group 2</td>
    <td>4</td> 
    <td>(5.0,7.0)</td>
  </tr>
</table><br>
The remaining individuals are now examined in sequence and allocated to the cluster to which they are closest, in terms of Euclidean distance to the cluster mean. The mean vector is recalculated each time a new member is added. This leads to the following series of steps:<br>
It can further done with more iteration<br>
<a href="https://http://mnemstudio.org/clustering-k-means-example-1.htm">You can find it here</a>


