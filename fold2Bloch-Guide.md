This program is intended to unfold the first-principle band structure of supercells obtained with [WIEN2k](http://www.wien2k.at/). It computed the Bloch spectral weight, which amounts to a Bloch k-character of the particular energy eigenstates. It is implied that the supercell lattice vectors `a_s` are constructed from the primitive unit cell lattice vectors `a_p` using a `[P]` matrix (same as in VESTA):

    a_s(i) = sum_j a_p(j)*P(j,i)      i,j = 1, 2, 3

This information is also used for unfolding. The spectral weight is computed based on the plane wave coefficients read from a vector-file. Results of the calculations a stored in the file **case.f2b**, which contains the unfolded k-points, eigenvalues and the Bloch weights. Since the obtained band structure is somewhat different from the regular one, a set of utilities is provided in order to assist with visualization.

### Execution

The program is executed from a command line in a directory of the case file. Possible modes are:

       # get help
       fold2Bloch -h

       # real calculation (inversion symm.)
       fold2Bloch -r case.vector[_1] ...
           "'P11 P12 P13:P21 P22 P23:P31 P32 P33'"

       # complex calc. (no inv. symm.)
       fold2Bloch -c case.vector[_1] ...
           "'P11 P12 P13:P21 P22 P23:P31 P32 P33'"

       # complex calc. implied
       fold2Bloch case.vector[_1] ...
           "'P11 P12 P13:P21 P22 P23:P31 P32 P33'"

       # spin-orbit coupling without -sp
       fold2Bloch -so case.vectorso[_1] case.vectorsodn[_1] ...
           case.normsoup[_1] case.normsodn[_1] ...
           "'P11 P12 P13:P21 P22 P23:P31 P32 P33'" 

       # spin-orbit coupling with -sp
       fold2Bloch -so case.vectorsoup[_1] case.vectorsodn[_1] ...
           case.normsoup[_1] case.normsodn[_1] ...
           "'P11 P12 P13:P21 P22 P23:P31 P32 P33'" 

Options:

    [-r] is an option indicating real calculation

    [-c] is an option indicating complex calculation (default)

    case.vector[_1] is a wave function file (can also be written as case.vector[up/dn])

**Important**: Use quotations to input the [P] matrix exactly (!) as shown in this help. Here is a sample of the matrix for unfolding a `sqrt(2) x sqrt(2) x 2` cell: `"'1 -1 0:1 1 0:0 0 2'"` Requirements for the [P] transformation matrix:
* The determinant of [P] should be a positive integer number.
* All coefficients `P_ij` should be integer (positive, negative, or 0).



### Output Sample

Below are three randomly selected parts from an output `case.f2b` file. The data is presented as follows (from left to right columns):

    New K Values (x, y, z)           Eig. (Ry)  Weight
    0.000000   0.000000   0.000000  -6.237252   0.231932
    0.000000   0.000000   0.250000  -6.237252   0.120477
    0.000000   0.000000   0.500000  -6.237252   0.231555
    0.000000   0.000000   0.750000  -6.237252   0.120477
    0.500000   0.500000   0.000000  -6.237252   0.051039
    0.500000   0.500000   0.250000  -6.237252   0.096733
    0.500000   0.500000   0.500000  -6.237252   0.051054
    0.500000   0.500000   0.750000  -6.237252   0.096733
    0.000000   0.000000   0.000000  -6.237251   0.207503
    0.000000   0.000000   0.250000  -6.237251   0.142842
    0.000000   0.000000   0.500000  -6.237251   0.208042
    0.000000   0.000000   0.750000  -6.237251   0.142842
    0.500000   0.500000   0.000000  -6.237251   0.060496
    0.500000   0.500000   0.250000  -6.237251   0.088881
    0.500000   0.500000   0.500000  -6.237251   0.060514