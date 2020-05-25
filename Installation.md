1. Clone the repository

   `git clone https://github.com/rubel75/fold2Bloch-Wien2k`

2. Enter the directory

   `cd fold2Bloch-Wien2k`

4. Compile the program:

   `ifort -free util.F line_count.F90 NewK.F90 Sort.F90 SortC.F90 read_norms.F90 fold2Bloch.F90 -o fold2Bloch`

   or

   `gfortran -ffree-form util.F line_count.F90 NewK.F90 Sort.F90 SortC.F90 read_norms.F90 fold2Bloch.F90 -o fold2Bloch`

   or for debugging

   `ifort -g -traceback -check all -debug all -free util.F line_count.F90 NewK.F90 Sort.F90 SortC.F90 fold2Bloch.F90 -o fold2Bloch`

Notes:
* use the same compiler as for WIEN2k
* gfortran compiler is note tested