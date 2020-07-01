Welcome to the my dolfinx wiki!

I am attempting to modify dolfinx to support a finite element method for functions and differential equations in more than three dimensions. My current understanding of what needs to be accomplished is:
* Support for mesh generation in higher dimensions
    * Create inbuilt meshes in cpp/dolfinx/generation
    * Fork mshr project and develop higher dimensional features
* Support for higher dimensional meshes internally
    * Add higher dimensional cell types
        * cpp/dolfinx/mesh/cell_types.h
            * added extra elements to the enum CellType of 4Simplex, 5Simplex, 6Simplex, 7Simplex, 8Simplex, octachoron, deca5tope, dodeca6tope, tetradeca7tope, and hexadeca8tope. This enumerates to an `int` which represents the number of "nodes" make up the cells. The choice of names at this point might be technicaly incorrect.
        * cpp/dolfinx/mesh/cell_types.cpp
    * Explore the functionality in the rest of the mesh folder and check for compatibility. Possibly extensive rewrites required to mesh.cpp, but unknown at this point
* Assembly of differential forms over such high dimensional meshes into matrix and vectors of coefficents