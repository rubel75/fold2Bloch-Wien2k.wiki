This program is intended to unfold the first-principle band structure of supercells obtained with [WIEN2k](http://www.wien2k.at/). It computed the Bloch spectral weight, which amounts to a Bloch k-character of the particular energy eigenstates. The program perform  represents the relative weight of Bloch k-vector associated with particular eigenvalue E(K) generates new K values and their weight of an unfolded spectrum function (postscript file case.unfolded) based on the user’s input of number and direction of folds as one of the execution arguments (x:y:z). For the calculations program uses coefficients and their vectors, K values, and eigenvalues found in case.vector file. In addition, it compares the number of K values executed in case.vector file with number of K values found in case.klist. Fold2Bloch also uses case.struct file to read the information about the element structure, which in turn, is used only for case.vector reading purposes only, and it does not affect any of the calculations. (The program was based on vec2ascii.f90, from which only the file reading methods were used.)

# **Compiling Instructions**


Go to the directory where fold2Bloch.f90 is located. Then type the following:

**`ifort -warn all -free fold2Bloch.f90 -o fold2Bloch`**

**Execution**

The program unfolder is executed by invoking the following command from the directory of the case file:

**`./fold2Bloch [-r/-c] case.vector[_1] x:y:z`**

Where:

**“./”** represents the program’s directory

**[-r]** is an option indicating real calculation

**[-c]** is an option indicating complex calculation (default)

**.vector[_1]** can also be written as .vector_up/_down and so on
         depending on the case

**x:y:z** are integer values( >0) that represent a multiplicity in the corresponding direction used when constructing the super-cell; separated by “**:**”

Ex.

**`/home/fold2Bloch/fold2Bloch –r 6-atoms.vector 1:2:3`**

# **Output Sample**

Below are three randomly selected parts from an output file. The data is presented as follows (from left to right columns):

    New K Values (x, y, z)           Eigenvalue  Weight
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

