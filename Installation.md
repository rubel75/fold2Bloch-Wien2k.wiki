**1)** Download **fold2Block.tgz** package.

**2)** Create a directory called **/fold2Bloch**

`$ mkdir fold2Bloch`

**3)** Extract the contents of **fold2Bloch.tgz** into newly created directory:

`$ tar zxvf backups.tgz -C ~/fold2Bloch`

**4)** Compile the program:

`$ ifort -warn all - traceback -free util.F fold2Bloch.f90 -o fold2Bloch`