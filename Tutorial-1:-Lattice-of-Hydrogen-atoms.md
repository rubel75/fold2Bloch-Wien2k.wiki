This tutorial should take roughly 10min to complete (steps 1-10). The time was based on 4 thread processing.

1. Create a working directory called /6-atom2D

 `mkdir 6-atom2D`

2. Download _6-atom2D.struct_ and _6-atom2D.klist_band_ files from (https://github.com/rubel75/fold2Bloch/tree/master/Utils/Tutorials/Tutorial%201) into your working directory.

3. Run Wien2k initialization:

 `init_lapw -b -numk 100`

 or -h for help

4. Run regular SCF calculation:

 `run_lapw`

5. Adjust generate the vector file (6-atom2D.vector) for the list of k-points in _6-atom2D.klist_band_

 `x lapw1 -band`

 Please make shire that the `SCRATCH` variable points to your work directory. The list of k-points spans the path shown on the figure below.

 ![](https://github.com/rubel75/fold2Bloch/raw/master/Utils/Tutorials/Tutorial%201/Images/f2b.PNG)

6. Once all the spectrum files have been created, make sure that 6-atom2D.vector exists:

 `ls | grep *.vector`

     [stud2@feynman f2b]$ ls | grep *.vector
     6-atom2D.vector


**7)** Create a new directory within /6-atom2D called f2b:

`$ mkdir f2b`

**8)** Copy 6-atom2D.vector, .struct and .klist_band files to the f2b directory and then go there:

`$ cp 6-atom2D.vector 6-atom2D.struct 6-atom2D.klist_band f2b`

`$ cd f2b`

**9)** Rename 6-atom2D.klist_band to 6.atom2D.klist:

`$ mv 6-atom2D.klist_band 6-atom2D.klist` 

(Note: if the **6-atom2D.klist** has been tampered with or is missing, **fold2Bloch** will still run and perform all the calculations, but it will advise you if it's missing or the number of K-points is inconsistent with the **6-atom2D.vector**)

**10)** Now that we have all the files we can run **fold2Bloch**:

`$ ~/fold2Bloch/fold2Bloch -c 6-atom2D.vector 1:2:3`


(Note: You do not need to indicate `-c` (complex calculation) because it is default, however, you do need to indicate `-r` if the calculation is REAL)

After running **fold2Bloch**, you should see the following:

>                 ***********************
>                 ** Fold2Bloch V 1.05 **
>                 ** Build May 20, 2014 **
>                 ***********************
>       Complex calculation indicated
>       FILE TO PROCESS: 6-atom2D.vector                                          
>       /\/\/\ UNFOLDING VECTOR FILE /\/\/\
>       Processing K-Point: 0.000 0.909 0.000
>       Processing K-Point: 0.000 0.818 0.000
>       Processing K-Point: 0.000 0.727 0.000
>       Processing K-Point: 0.000 0.636 0.000
>       Processing K-Point: 0.000 0.545 0.000
>       Processing K-Point: 0.000 0.455 0.000
>       Processing K-Point: 0.000 0.364 0.000
>       Processing K-Point: 0.000 0.273 0.000
>       Processing K-Point: 0.000 0.182 0.000
>       Processing K-Point: 0.000 0.091 0.000
>       Processing K-Point: 0.000 0.000 0.000
>       Processing K-Point: 0.000 0.000 0.867
>       Processing K-Point: 0.000 0.000 0.733
>       Processing K-Point: 0.000 0.000 0.600
>       Processing K-Point: 0.000 0.000 0.467
>       Processing K-Point: 0.000 0.000 0.333
>       Processing K-Point: 0.000 0.000 0.200
>       Processing K-Point: 0.000 0.000 0.067
>       \/\/\/ UNFOLDING FINISHED SUCCESSFULLY \/\/\/
>       Number of K points processed:          18
>       Data was written to: 6-atom2D.unfolded
>       Data format: KX, KY, KZ, Eigenvalue(Ry), Weight
>       6-atom2D.klist matches the vector file.

Notice how it says "**6-atom2D.klist matches the vector files**", indicating that **.klist** and **.vector** files have the same number of k-points.

**11)** Compare the data from **6-atom2D.unfolded** that was just created with the following:

(The complete 6-atom2D.unfolded can be found here: https://github.com/rubel75/fold2Bloch/blob/master/Utils/Tutorials/Tutorial%201/6-atom2D.unfolded)

>      [stud2@feynman f2b]$ head 6-atom2D.unfolded
>      0.000000   0.454545   0.000000  -0.874353   0.000000
>      0.000000   0.454545   0.333333  -0.874353   0.000000
>      0.000000   0.454545  -0.333333  -0.874353   0.000000
>      0.000000  -0.045455   0.000000  -0.874353   1.000000
>      0.000000  -0.045455   0.333333  -0.874353   0.000000
>      0.000000  -0.045455  -0.333333  -0.874353   0.000000
>      0.000000   0.454545   0.000000  -0.424257   0.000000
>      0.000000   0.454545   0.333333  -0.424257   0.000000
>      0.000000   0.454545  -0.333333  -0.424257   0.000000
>      0.000000  -0.045455   0.000000  -0.424257   0.000000


You can plot the data in 6-atom2D.unfolded using the ubs.m script (https://github.com/rubel75/fold2Bloch/blob/master/Utils/ubs.m) and you should have a parabola just like the one below:

![](https://github.com/rubel75/fold2Bloch/raw/master/Utils/Tutorials/Tutorial%201/Images/Graph.PNG)