## Mar 2, 2023:
### Updates:
1. Work on GradientData class to validate gradient options

### TODOs:
1. look into `build_directional_weight_map` and `get_direction_length`. Refer to new gradient schema wiki for details on directional gradient.



## Jan 31, 2023:
### Updates 
1. PR Updates:
  - Finished the scaled distance PR
  - Any outstanding issues from Ruge's PR (megan will review today) 
2. Update and continued discussion of jitter error issue - debugging idea to run analysis at each step to identify the first ingr that is packed too close to identify issue
  #### notes from discussion: 
  - are point distances being updated with a `-1` when a packing failed at that location? 
  - effects of jitter attempts number, if we increase it a large amount will the error go away?
  - what are the biases in how we are sampling the jitter space around a grid point? square root of r to avoid more likely sampling at the center of the sphere. 
  - more efficient selection of point within sphere without having to reject the outside of the sphere 
  - debug sparse grid spacing aberration  
### TODOs:
1. run similarity analysis on new scaled distance code (Saurabh)
    - consider pulling packing id from recipe version to display in similarity heatmaps
2. post images to AWS for auto validation (Megan)
3. compare contents of local items and database items instead of just strings (Ruge) 