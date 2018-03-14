# Method1 
the first thing I try is using polynomial approximation of 2D azimuth and elevation space to ray hit length 

pros : most general, inclusive 

cons : warping of un-hitted region  / computational time?

# method2 
using sampled raycasting result, perform integer-mixed methodlogy

pros: don't need approximation 

cons: limited proposal  