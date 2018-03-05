Everything before 23/02/18 not detailed. Everything after is logged below.

**05/03/18**
So I'm terrible at updating this...

I've used all the work from _I2lTEST4_ to create _imagesToArray_.

This script opens a directory, iterates through the images stored inside (skipping those which don't fit the format) while extracting the camera and image number data from the name.

It then uses the cam number to _in the future_ do camera distortion corrections and the image number to calculate the z value. Then for each image it extracts the xy points, appends the z and writes to an array of all points (`allPoints`). 
Because two cameras are used, each will capture the xy planes at different distortions depending on the distance from lens. So if a plane is captured from 2 cameras at the same time, 2 sets of data exist which are not going to be the same, even allowing for lens correction.

As such, one needs removing and so a _duplicate removal function_ was created that only removes values within a certain tolerance of the original.

Also, it prints out status feedback along the way!