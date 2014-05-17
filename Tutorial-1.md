**If fold2Bloch had already been compiled, skip to step 3.**

Once all the spectrum files have been created, change to that directory and make sure that there are **6-atom2D.list**, **6-atom2D.struct**, and 6-atom2D.vector files in the directory. (Note: if the **6-atom2D.klist** has been tampered with or is missing, **fold2Bloch** will still run and perform all the calculations, but it will advise you if it's missing or the number of K-points is inconsistent with the **6-atom2D.vector**)

`$ cd ~/6-atom2D/`

`$ ls -R | egrep "6-atom2D.vector$|6-atom2D.klist$|6-atom2D.struct$"`

Now that we have all the files we can run **fold2Bloch**:

`$ ~/fold2Bloch/fold2Bloch -c 6-atom2D.vector 1:2:3`

                      OR
`$ ~/fold2Bloch/fold2Bloch 6-atom2D.vector 1:2:3`

You do not need to indicate `-c` (complex calculation) because it is default, however, you do need to indicate `-r` if the calculation is REAL.

After running fold2Bloch, you should see the following:
![After fold2Bloch has finished](https://github.com/rubel75/fold2Bloch/raw/master/Images/fold2Bloch%20results.bmp)

