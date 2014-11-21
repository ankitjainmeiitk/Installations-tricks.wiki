**/ephwann_shuffle.f90**

imelt (rmelt) exceeds the integer upper limit in WRITE statement with string "Number of ep-matrix elements per pool". Calculate the imelt and rmelt, on the go in WRITE statements.


**/readigk.f90**

Change "lrigk = npwx + 3" to "lrigk = npwx + 5" for **parallel only**

change "read  (iunigk, rec = recn) itmp, npw0, igk0, itmp1" to "read  (iunigk, rec = recn) itmp, itmp, npw0, igk0, itmp1" for **parallel only**