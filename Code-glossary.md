If you're about to read the program's code, you should first read this page
to learn some terminology that is assumed.

# Scales

A volume can be resized to be smaller in scales. A scale is a non-negative
integer such that a volume at scale 's' is 1/(2^s).

# Neighbourhoods, radius, and neighbouring dims

A voxel in isolation does not provide enough information to be labelled
accurately. A context of what is around the voxel needs to be taken into
account as well. In this program, the context is considered to be a cube
centered at the voxel of interest. This cube is called the neighbourhood
of the voxel of interest and the side length of the cube is always an odd
number such that there is an equal amount of voxels on each side of the
voxel of interest. We call this equal amount the radius of the cube. For
example, if the cube length is 5 then its radius is 2. Given a radius of
'r', the cube has a side length of r+1+r = 2r+1.

Sometimes the neighbourhood should not be a cube but a square or a line that
is centered on the voxel of interest. In this case there are many such squares
and lines depending on which dimensions are used (slice, row, or column). To
specify the dimensions, a Python set of numbers is used such that the slice
is dimension 0, the row is dimension 1, and the column is dimension 2. This
set is called the neighbouring dims of the neighbourhood. The following
figure shows all the possible neighbouring dims for a cube neighbourhood:

![Neighbourhoods.](neighbourhoods.png "Neighbourhoods.")
