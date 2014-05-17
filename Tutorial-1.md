Once all the files have been created, change to that directory and make sure that there are `case.list`, `case.struct`, and `case.vector` files in the directory.

`$ cd ~/case/`

Now that we have all the files we can run `fold2Bloch`:

`$ ~/fold2Bloch/fold2Bloch -c case.vector 1:2:3`

After running fold2Bloch, you should see the following:
![After fold2Bloch has finished](https://github.com/rubel75/fold2Bloch/raw/master/Images/fold2Bloch%20results.bmp)

(Note: if the `case.klist` has been tampered with or is missing, fold2Bloch will still run and perform all the calculations, but it will advise you if it's missing or the number of K-points is inconsistent with the `case.vector`)