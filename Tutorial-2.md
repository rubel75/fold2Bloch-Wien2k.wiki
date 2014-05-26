# Tutorial 2
### This tutorial should take roughly 60min to complete (Steps 1-10). The time was based on 4 thread processing.

**1)** Create a working directory called /Ga8As7Bi1

`mkdir Ga8As7Bi1`

**2)** Download Ga8As7Bi1.struct and Ga8As7Bi1.klist_band files from (https://github.com/rubel75/fold2Bloch/tree/master/Utils/Tutorials/Tutorial%202) into your working directory.

**3)** Run initialization:

`$ init_lapw -b -numk 100`

 or -h for help

**4)** Run the calculations:

`$ run_lapw`

**5)** Adjust Ga8As7Bi1.vector according to Ga8As7Bi1.klist_band

`$ x lapw1 -band`

This adjusts the .vector file to only include K-points that interest us the most and can be seen on the following image:

![](https://github.com/rubel75/fold2Bloch/raw/master/Utils/Tutorials/Tutorial%201/Images/f2b.PNG)

**6)** Once all the spectrum files have been created, make sure that 6-atom2D.vector exists:

`$ ls | grep *.vector`

     [stud2@feynman f2b]$ ls | grep *.vector
     Ga8As7Bi1.vector


**7)** Create a new directory within /6-atom2D called f2b:

`$ mkdir f2b`

**8)** Copy Ga8As7Bi1.vector, .struct and .klist_band files to the f2b directory and then go there:

`$ cp Ga8As7Bi1.vector Ga8As7Bi1.struct Ga8As7Bi1.klist_band f2b`

`$ cd f2b`

**9)** Rename Ga8As7Bi1.klist_band to Ga8As7Bi1.klist:

`$ mv Ga8As7Bi1.klist_band Ga8As7Bi1.klist` 

(Note: if the **Ga8As7Bi1.klist** has been tampered with or is missing, **fold2Bloch** will still run and perform all the calculations, but it will advise you if it's missing or the number of K-points is inconsistent with the **Ga8As7Bi1.vector**)

**10)** Now that we have all the files we can run **fold2Bloch**:

`$ ~/fold2Bloch/fold2Bloch -c Ga8As7Bi1.vector 2:2:2`


(Note: You do not need to indicate `-c` (complex calculation) because it is default, however, you do need to indicate `-r` if the calculation is REAL)

After running **fold2Bloch**, you should see the following:

>                 ***********************
>                 ** Fold2Bloch V 1.05 **
>                 ** Build May 20, 2014 **
>                 ***********************
>       Complex calculation indicated
>       FILE TO PROCESS: Ga8As7Bi1.vector
>       /\/\/\ UNFOLDING VECTOR FILE /\/\/\
>       Processing K-Point: 0.500 0.000 0.000
>       Processing K-Point: 0.444 0.000 0.000
>       Processing K-Point: 0.389 0.000 0.000
>       Processing K-Point: 0.333 0.000 0.000
>       Processing K-Point: 0.278 0.000 0.000
>       Processing K-Point: 0.222 0.000 0.000
>       Processing K-Point: 0.167 0.000 0.000
>       Processing K-Point: 0.111 0.000 0.000
>       Processing K-Point: 0.056 0.000 0.000
>       Processing K-Point: 0.000 0.000 0.000
>       Processing K-Point:-0.056 0.000 0.000
>       Processing K-Point:-0.111 0.000 0.000
>       Processing K-Point:-0.167 0.000 0.000
>       Processing K-Point:-0.222 0.000 0.000
>       Processing K-Point:-0.278 0.000 0.000
>       Processing K-Point:-0.333 0.000 0.000
>       Processing K-Point:-0.389 0.000 0.000
>       Processing K-Point:-0.444 0.000 0.000
>       Processing K-Point: 0.500 0.500 0.000
>       Processing K-Point: 0.455 0.455 0.000
>       Processing K-Point: 0.409 0.409 0.000
>       Processing K-Point: 0.364 0.364 0.000
>       Processing K-Point: 0.318 0.318 0.000
>       Processing K-Point: 0.273 0.273 0.000
>       Processing K-Point: 0.227 0.227 0.000
>       Processing K-Point: 0.182 0.182 0.000
>       Processing K-Point: 0.136 0.136 0.000
>       Processing K-Point: 0.091 0.091 0.000
>       Processing K-Point: 0.045 0.045 0.000
>       Processing K-Point:-0.045-0.045 0.000
>       Processing K-Point:-0.091-0.091 0.000
>       Processing K-Point:-0.136-0.136 0.000
>       Processing K-Point:-0.182-0.182 0.000
>       Processing K-Point:-0.227-0.227 0.000
>       Processing K-Point:-0.273-0.273 0.000
>       Processing K-Point:-0.318-0.318 0.000
>       Processing K-Point:-0.364-0.364 0.000
>       Processing K-Point:-0.409-0.409 0.000
>       Processing K-Point:-0.455-0.455 0.000
>       \/\/\/ UNFOLDING FINISHED SUCCESSFULLY \/\/\/
>       Number of K points processed:          39
>       Data was written to: Ga8As7Bi1.unfolded
>       Data format: KX, KY, KZ, Eigenvalue(Ry), Weight
>       Ga8As7Bi1.klist matches the vector file.


Notice how it says "**Ga8As7Bi1.klist matches the vector files**", indicating that **.klist** and **.vector** files have the same number of k-points.

**11)** Compare the data from **Ga8As7Bi1.unfolded** that was just created with the following:

(The complete Ga8As7Bi1.unfolded can be found here: https://github.com/rubel75/fold2Bloch/blob/master/Utils/Tutorials/Tutorial%202/Ga8As7Bi1.unfolded)

>     [stud2@feynman f2b]$ head Ga8As7Bi1.unfolded
>      0.250000   0.000000   0.000000  -2.202982   0.092030
>      0.250000   0.000000   0.500000  -2.202982   0.142424
>      0.250000   0.500000   0.000000  -2.202982   0.142421
>      0.250000   0.500000   0.500000  -2.202982   0.123125
>     -0.250000   0.000000   0.000000  -2.202982   0.092030
>     -0.250000   0.000000   0.500000  -2.202982   0.142424
>     -0.250000   0.500000   0.000000  -2.202982   0.142421
>     -0.250000   0.500000   0.500000  -2.202982   0.123125
>      0.250000   0.000000   0.000000  -2.202885   0.086495
>      0.250000   0.000000   0.500000  -2.202885   0.126260



You can plot the data in Ga8As7Bi1.unfolded using the ubs.m script (https://github.com/rubel75/fold2Bloch/blob/master/Utils/ubs.m) and you should have a parabola just like the one below:

![](https://github.com/rubel75/fold2Bloch/raw/master/Utils/Tutorials/Tutorial%201/Images/Graph.PNG)