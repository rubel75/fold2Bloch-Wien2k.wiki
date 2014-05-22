**1)** Create a working directory called /6-atom2D

**2)** Download 6-atom2D.struct file from /Tutorial 1 into your working directory directory.

**3)** Run initialization:

`$ init_lapw -b -numk 100` or -h for help

**X)** Create a 6-atom Hydrogen case called 6-atom2D. ?

**5)** Once all the spectrum files have been created, change to that directory and make sure that there are **6-atom2D.list**, **6-atom2D.struct**, and 6-atom2D.vector files in the directory. (Note: if the **6-atom2D.klist** has been tampered with or is missing, **fold2Bloch** will still run and perform all the calculations, but it will advise you if it's missing or the number of K-points is inconsistent with the **6-atom2D.vector**)

`$ cd ~/6-atom2D/`

`$ ls -R | egrep "6-atom2D.vector$|6-atom2D.klist$|6-atom2D.struct$"`

**6)** Now that we have all the files we can run **fold2Bloch**:

`$ ~/fold2Bloch/fold2Bloch -c 6-atom2D.vector 1:2:3`

                      OR
`$ ~/fold2Bloch/fold2Bloch 6-atom2D.vector 1:2:3`

You do not need to indicate `-c` (complex calculation) because it is default, however, you do need to indicate `-r` if the calculation is REAL.

After running **fold2Bloch**, you should see the following:

                `***********************`
                `** Fold2Bloch V 1.04 **`
                `** Build May 6, 2014 **`
                `***********************`
      `Complex calculation assumed (default)`
      `FILE TO PROCESS: 6-atom2D.vector`
      `/\/\/\ UNFOLDING VECTOR FILE /\/\/\`
      `\ processing file`
      `\/\/\/ UNFOLDING FINISHED SUCCESSFULLY \/\/\/`
      `Number of K points processed:        288`
      `Data was written to: 6-atom2D.unfolded`
      `Data format: KX, KY, KZ, Eigenvalue(Ry), Weight`
      `6-atom2D.klist matches the vector file.`


Notice how it says "**6-atom2D.klist matches the vector files**", indicating that **.klist** and **.vector** files have the same number of k-points.

**7)** Compare the data from **6-atom2D.unfolded** that was just created with the one in Tutorial 1.