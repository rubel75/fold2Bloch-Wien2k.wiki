This program is intended to unfold the first-principle band structure of supercells obtained with [WIEN2k](http://www.wien2k.at/). It computed the Bloch spectral weight, which amounts to a Bloch k-character of the particular energy eigenstates. It is implied that the supercell lattice vectors `a_s` are constructed from the primitive unit cell lattice vectors `a_p` using a `[P]` matrix (same as in VESTA):

    a_s(i) = sum_j a_p(j)*P(j,i)      i,j = 1, 2, 3

This information is also used for unfolding. The spectral weight is computed based on the plane wave coefficients read from a vector-file. Results of the calculations a stored in the file **case.f2b**, which contains the unfolded k-points, eigenvalues and the Bloch weights. Since the obtained band structure is somewhat different from the regular one, a set of utilities is provided in order to assist with visualization.

### Execution

The program is executed from a command line in a directory of the case file. Possible modes are:

       # get help
       fold2Bloch -h

       # real calculation (inversion symm.)
       fold2Bloch -r case.vector[_1] ...
           "''P11 P12 P13:P21 P22 P23:P31 P32 P33''"

       # complex calc. (no inv. symm.)
       fold2Bloch -c case.vector[_1] ...
           "''P11 P12 P13:P21 P22 P23:P31 P32 P33''"

       # complex calc. implied
       fold2Bloch case.vector[_1] ...
           "''P11 P12 P13:P21 P22 P23:P31 P32 P33''"

       # spin-orbit coupling without -sp
       fold2Bloch -so case.vectorso[_1] case.vectorsodn[_1] ...
           case.normsoup[_1] case.normsodn[_1] ...
           "''P11 P12 P13:P21 P22 P23:P31 P32 P33''" 

       # spin-orbit coupling with -sp
       fold2Bloch -so case.vectorsoup[_1] case.vectorsodn[_1] ...
           case.normsoup[_1] case.normsodn[_1] ...
           "''P11 P12 P13:P21 P22 P23:P31 P32 P33''" 

**Important**: Use quotations to input the [P] matrix exactly (!) as shown in this help. Here is a sample of the matrix for unfold `sqrt(2) x sqrt(2) x 1` cell: `"'1 -1 0:1 1 0:0 0 1'"` The determinant of [P] should be a positive integer number.

Where:

    [-r] is an option indicating real calculation

    [-c] is an option indicating complex calculation (default)

    case.vector[_1] is a wave function file (can also be written as case.vector[up/dn])

### Output Sample

Below are three randomly selected parts from an output `case.f2b` file. The data is presented as follows (from left to right columns):

    New K Values (x, y, z)           Eig. (Ry)  Weight
    0.000000   0.000000   0.000000  -0.884864   1.000000
    0.000000   0.000000   1.000000  -0.884864   0.000000
    0.000000   0.000000  -1.000000  -0.884864   0.000000
    0.000000   1.000000   0.000000  -0.884864   0.000000
    0.000000   1.000000   1.000000  -0.884864   0.000000
    0.000000   1.000000  -1.000000  -0.884864   0.000000
    0.000000   0.000000   0.000000  -0.432062   0.000000
    0.000000   0.000000   1.000000  -0.432062   0.500000
    0.000000   0.000000  -1.000000  -0.432062   0.500000
    0.000000   1.000000   0.000000  -0.432062   0.000000
    0.000000   1.000000   1.000000  -0.432062   0.000000
    0.000000   1.000000  -1.000000  -0.432062   0.000000
    0.000000   0.000000   0.000000  -0.432062   0.000000
    0.000000   0.000000   1.000000  -0.432062   0.500000
    0.000000   0.000000  -1.000000  -0.432062   0.500000
    0.000000   1.000000   0.000000  -0.432062   0.000000
    0.000000   1.000000   1.000000  -0.432062   0.000000
    0.000000   1.000000  -1.000000  -0.432062   0.000000

    -0.333333   0.666667   0.500000   1.574788   0.499999
    -0.333333   0.666667   1.500000   1.574788   0.000000
    -0.333333   0.666667  -0.500000   1.574788   0.500001
    -0.333333  -0.333333   0.500000   1.574788   0.000000
    -0.333333  -0.333333   1.500000   1.574788   0.000000
    -0.333333  -0.333333  -0.500000   1.574788   0.000000
    -0.333333   0.666667   0.500000   1.574788   0.500001
    -0.333333   0.666667   1.500000   1.574788   0.000000
    -0.333333   0.666667  -0.500000   1.574788   0.499999
    -0.333333  -0.333333   0.500000   1.574788   0.000000
    -0.333333  -0.333333   1.500000   1.574788   0.000000
    -0.333333  -0.333333  -0.500000   1.574788   0.000000

    -0.333333  -0.166667   0.000000  -0.403296   1.000000
    -0.333333  -0.166667   1.000000  -0.403296   0.000000
    -0.333333  -0.166667  -1.000000  -0.403296   0.000000
    -0.333333   0.833333   0.000000   0.040617   0.000000
    -0.333333   0.833333   1.000000   0.040617   0.000000
    -0.333333   0.833333  -1.000000   0.040617   0.000000
    -0.333333  -0.166667   0.000000   0.040617   0.000000
    -0.333333  -0.166667   1.000000   0.040617   0.500003
    -0.333333  -0.166667  -1.000000   0.040617   0.499997
    -0.333333   0.833333   0.000000   0.040617   0.000000
    -0.333333   0.833333   1.000000   0.040617   0.000000
    -0.333333   0.833333  -1.000000   0.040617   0.000000
    -0.333333  -0.166667   0.000000   0.040617   0.000000
    -0.333333  -0.166667   1.000000   0.040617   0.499997
    -0.333333  -0.166667  -1.000000   0.040617   0.500003





# **Subroutines and Functions**

## **Subroutine Progress**

> Progress compares K point currently being process with the total number of K points and calculates percent complete. It then outputs the results to the screen for the user to know.

## Parameters

### Input:
nkcount, nkpoints

* nkcount	: current K point being processed
* nkpoints	: total number of K points

### Output:
NONE

### Local:
bar
* bar	: string containing the screen message  

## Function Line_count
> This function determines the number of K points by counting lines in **case.klist**.

## Parameters

### Input:
unitklist
* unitklist	: identifier for **case.klist** file

### Output:
NONE
### Local:
temp, ioEndStat
* temp		: dummy argument used for reading in a line
* ioEndStat	: Boolean which is **TRUE** when reached end of file

## Subroutine NewK
> This subroutine finds new K values for the unfolded spectrum. The K values are determined based on how many times and in what direction the function needs to be unfolded, which gives us the shape and size of the unfolded Brillouin zone.

## Parameters
### Input:

 X, Y, Z, FX, FY, FZ

* X       : Original K point coordinate in the x-plane
* Y	: Original K point coordinate in the y-plane
* Z	: Original K point coordinate in the z-plane
* FX	: Number of folds in the X direction
* FY	: Number of folds in the Y direction
* FZ	: Number of folds in the Z direction

### Output:
NKVal
* NKVal	: 2D array containing x-y-z coordinates of new K points.

### Local:
field_x, field_y, field_z, TX, TY, TZ, loop, i, j, k, size
* field_x	: size of unfolded Brillouin zone in X direction
* field_y	: size of unfolded Brillouin zone in Y direction
* field_z	: size of unfolded Brillouin zone in Z direction
* TX	: temporary holds the X coordinate of a new K point
* TY	: temporary holds the Y coordinate of a new K point
* TZ	: temporary holds the Z coordinate of a new K point
* loop	: points to a place in NKVal to store a new K point
* I, j, k	: counters for x, y, and z directions respectively
* size	: number of new K points, used for NKVal allocation

## Subroutine Sort
> This subroutine sorts energy coefficients into appropriate groups and finds each group’s weight on the unfolded spectrum. Number of groups corresponds to the number of new K points found in **NewK**. The coefficients are sorted based on their relative position to the Gamma point.

## Parameters
### Input:
FX, FY, FZ, Vector, Coef, NV, Orb
* FX, FY, FZ	: number of folds in each directions (see **NewK**)
* Vector		: array containing x-y-z coordinates of each energy coefficient
* Coef		: array containing energy coefficients for a specific Eigenvalue
* NV		: number of vectors, and coefficients (one vector per coefficient)
* Orb		: number of local orbitals (excluded from our calculations)
* Output
* Weights
* Weights	: an array containing weights of each group
* Local
* TGroup, Sums, counter, sumtot, remainder_x, remainder_y, remainder_z, j, k, l, p, el
* TGroup	: an array containing groups of sorted coefficients
* Sums		: an array containing sums of squared coefficients in each group
* counter	: an array that keeps track of number of coefficients in each group
* sumtot	: total sum of sums of each group
* reminader_x	: relative position of each coefficient in x-axis 
* reminader_y	: relative position of each coefficient in y-axis
* reminader_z	: relative position of each coefficient in z-axis
* j, k, l		: counters cycling through each group
* p		: counter for elements in each group
* el		: points to a location in Sums to store the next value

## Subroutine SortC
> SortC has the exact same function as the subroutine Sort does, but it deals with complex numbers. 

## Parameters
> All the parameters are exactly the same as in **Sort**, except for **TGroupC** and **CoefC**. Basically they have the same function, but they hold complex numbers. Also, Sums of each group are not based on squares of each coefficient, but rather on multiplication by its conjugate.

## MAIN
## Parameters
### Input
Vectorname, folds, stru, nkpoints, Coef/CoefC, Vectors, Eigval, KX, KY, KZ, KNAME, NV, NE, WEIGHT
* Vectorname	: Case name inputted as part of the initial arguments by user
* folds		: Initial argument (x:y:z), indicating number and direction of folds
* stru		: ? struct_read from case.struct
* nkpoints	: Total number of K points read from case.klist
* Coef/CoefC	: Array of coefficients read from case.vector. CoefC if complex used
* Vectors	: Array of vectors read from case.vector
* Eigval		: List of Eigenvalues
* KX, KY, KZ	: K point coordinates, read from case.vector
* KNAME	: number of K point being processed read from case.vector
* NV		: number of vectors taken in from case.vector
* NE		: number of Eigenvalues read from case.vector
* WEIGHT	: weight of the K point being processed from case.vector

### Output
NKVal, Eigval, Weights
* NKVal		: New K points after unfolding
* Eigval		: Original Eigenvalues
* Weights	: Weight of each new K point for a certain Eigenvalue

### Local
Seedname, num_args, argcount, args, jatom, I, j, k, jl, jj, k, q, lmax, lomax, nloat, field, unitklist, unitstruct, unitvector, unittargetvector, usecomplex, dir, Orb, FoldX, FoldY, FoldZ, ios, iocplx, nkcount, E, ELO, targetvectorfileend
* Seedname	: case name without any extention
* num_args	: number of initial arguments
* argcount	: counts through each argument as they are processed
* args		: list of all initial arguments
* jatom		: used as a counter
* l,j,k,jl,jj,k,q	: integer counters used for loop iteration
* lmax		: highest L+1 in basis function (not used for calculations)
* lomax		: maximum number of local orbitals (not used for calculations)
* nloat		: number of different types of local orbitals (not used for calculations)
* field		: size of the unfolded Brillouin zone
* unitklist	: case.klist file identifier
* unitstruct	: case.struct file identifier
* unitvector	: case.vector file identifier
* unittargetvector : output file identifier case.unfolded
* usecomplex	: if [-c]  was indicated, usecomplex is TRUE
* dir		: if an input file exists, dir is TRUE
* Orb		: number of local orbitals
* FoldX		: number of folds in x-axis
* FoldY		: number of folds in y-axis
* FoldZ		: number of folds in z-axis
* ios		: end of file identifier, if less than 0, then the end was reached
* iocplx		: input requires more data Error trap, used to see if [-r]  was forgotten
* nkcount	: counts the number of K points processed
* E, ELO	: arrays containing element structure information (read from case.struct)
*                        in this case, they are used for case.vector[_1] reading purposes only

