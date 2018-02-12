## How to use code  
`python pagerank.py file`  
Returns the pagerank for file graph with hardcoded precision.  
You can edit python variables to modify precision and teleportation probability  
> Line 89 : PRC => Precision of PageRank  
> Line 91 : LMD => Moving by link (not teleport) repartition  
 
   
`python generator.py N fileName`  
Generates a graph named files/fileName.txt of N pages  
Next page has log(N)/N probability to be referenced by a given page (Unconsidering self referencing)  
  
**ATD TP1, Master 1 Informatique, Université Grenoble Alpes**