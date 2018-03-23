# cost function 
## distance & tracking cost 
easy... just [g-p+view_vector]^2 + (r-r_d)^2

## visibility cost 
objective: **stay way** from occluded region in binary matrix 

### method1 
finding maximum box around current azimuth and elevation 
pros: easy to formulate, just distance from the center of box => optimization good and stable  
cons: 1. finding box in binary matrix ... very inflexible? 
      2. box approximation to unoccluded region ... 

### method2 
signed distance transform -> interpolation or B-spline surface 
B-spline:https://en.wikipedia.org/wiki/B-spline


pros: 1. no approximation needed. can exploit cast result as it is. 
      2. B-spline can be a constraint function ... so better to study. 
cons: optimization on piece wise? B spline curve  
  
