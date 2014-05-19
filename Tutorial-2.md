**1)*** Download 4-atom.struct and 4-atom.klist files from /Tutorial 2 directory.

**X)** Create a 4-atom Hydrogen case called 4-atom. ?

**5)** Once all the spectrum files have been created, change to that directory and make sure that there are **4-atom.list**, **4-atom.struct**, and 4-atom.vector files in the directory. (Note: if the **4-atom.klist** has been tampered with or is missing, **fold2Bloch** will still run and perform all the calculations, but it will advise you if it's missing or the number of K-points is inconsistent with the **4-atom.vector**)

`$ cd ~/4-atom/`

`$ ls -R | egrep "4-atom.vector$|4-atom.klist$|4-atom.struct$"`

**6)** Now that we have all the files we can run **fold2Bloch**:

`$ ~/fold2Bloch/fold2Bloch -c 4-atom.vector 1:1:4`

                      OR
`$ ~/fold2Bloch/fold2Bloch 4-atom.vector 1:1:4`

You do not need to indicate `-c` (complex calculation) because it is default, however, you do need to indicate `-r` if the calculation is REAL.

After running **fold2Bloch**, you should see the following:

                `***********************`
                `** Fold2Bloch V 1.04 **`
                `** Build May 6, 2014 **`
                `***********************`
      `Complex calculation assumed (default)`
      `FILE TO PROCESS: 4-atom.vector`
      `/\/\/\ UNFOLDING VECTOR FILE /\/\/\`
      `\ processing file`
      `\/\/\/ UNFOLDING FINISHED SUCCESSFULLY \/\/\/`
      `Number of K points processed:        1728`
      `Data was written to: 6-atom2D.unfolded`
      `Data format: KX, KY, KZ, Eigenvalue(Ry), Weight`
      `4-atom.klist matches the vector file.`


Notice how it says "**4-atom.klist matches the vector files**", indicating that **.klist** and **.vector** files have the same number of k-points.

**7)** Compare the data from **4-atom.unfolded** that was just created with the one in Tutorial 1.