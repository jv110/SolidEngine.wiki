# aabb
## Constructors

aabb.new(x1, y1, z1, x2, y2, z2) or (pos1, pos2) - Returns a new aabb object with the specified boundaries.

## Methods

aabb:isAABBInside(aabb) - Checks whether the 2 AABBs overlap.

aabb:isInside(x, y, z) or (pos) - Check whether the point is inside the AABB.

aabb:matchParent() - Automatically match the parent's size.