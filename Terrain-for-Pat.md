Use `dmEnvironment::drawInitSpecial()` instead of `dmEnvironment::drawInit()` when initializing scene. This 'special' function first renders all triangular terrain patches (either flat or uneven) with single colored triangle strips, then it covers all flat quads (all four vertexes are of elevation **0**) with checkerboard pattern.   

Reduce `m_grid_resolution` to get a finer grid.

See this [commit](https://github.com/yiping/DynaMechs/commit/5e8430009ada307ff20c52820d1684eef71ad572) for more details. The committed code is Style 3 ready. 

***
Style 1 (checkerboard patch is 1/4 the size of terrain patch)
![style 1](https://github.com/yiping/image-repo/blob/master/hybrid_terrain2.png?raw=true)


***
Style 2 
![style 1](https://github.com/yiping/image-repo/blob/master/hybrid_terrain3.png?raw=true)



***
Style 3 
![style 1](https://github.com/yiping/image-repo/blob/master/hybrid_terrain4.png?raw=true)

