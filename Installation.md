**1)** Download **fold2Block.F90**, ""util.F", and "fetcharg.h" files.

**2)** Create a directory called **/fold2Bloch**

`$ mkdir fold2Bloch`

**3)** Put the 3 downloaded files into newly created directory:

`$ mv fold2Bloch.F90 util.F fetcharg.h ~/fold2Bloch`

**4)** Compile the program:

`$ ifort -warn all -traceback -free util.F fold2Bloch.F90 -o fold2Bloch`
Note: use the same compiler as for WIEN2k