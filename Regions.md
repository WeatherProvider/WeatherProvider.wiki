Defining an agency's administrative region is done with Geohash for performance purposes.

First, you will need to define the agency's region. This can be use any number of geohashes at any precision. For example, the United States may be defined as:

```
Lower 48:
c0
c2
c8
cb
f0
f2
f8
9p
9r
9x
9z
dp
dr
9n
9q
9w
9y
dn
dq
9m
9t
9v
dj
9u
dh

Alaska:
bk
bs
bu
b5
b7
be
bg
b6
bd
bf
c4
c1
zc
b1
b3

Hawaii:
87
8e
```

If you were looking at a map of these hashes, you may notice that the boundaries overlap with other countries, such as Canada and Mexico. This is OK. Defining multiple agencies within the same boundary is acceptable.

If there are multiple agencies within the same boundary, the agency defined with the most precision is chosen. If the precision is the same, then the agency with the smallest boundary will be chosen.