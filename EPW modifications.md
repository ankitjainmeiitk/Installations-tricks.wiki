**/ephwann_shuffle.f90**

imelt (rmelt) exceeds the integer upper limit in WRITE statement with string "Number of ep-matrix elements per pool". Calculate the imelt and rmelt, on the go in WRITE statements.




**/readigk.f90**

Change "lrigk = npwx + 3" to "lrigk = npwx + 5" for **parallel only**

change "read  (iunigk, rec = recn) itmp, npw0, igk0, itmp1" to "read  (iunigk, rec = recn) itmp, itmp, npw0, igk0, itmp1" for **parallel only**




**selfen_phon.f90**


ADD THE FOLLOWING LINES TOWARDS THE END OF FILE BEFORE DEFINING FORMATS

* > ``#ifdef __PARA``
* >    ``IF (my_pool_id == 0) THEN``
* >       ``OPEN(unit=6633, file='./phonon_width.elph', access='APPEND',action='WRITE',position='APPEND')``
* >       ``IF(iq .eq. 1) THEN``
* >          ``WRITE(6633,'(A)') 'q-point followed by frequency (meV) and phonon-linewidths (meV) for all modes. '``
* >          ``WRITE(6633,6634) degaussw0*ryd2mev``
* >          ``WRITE(6633,'(A)') 'Please note that phonon-lifeyimes are hbar/phonon-linewidths, where phonon-linewidths are written in this file'``
* >       ``ENDIF``
* >       ``WRITE(6633,6631) xqf(1,iq),xqf(2,iq),xqf(3,iq) ``
* >       ``DO imode = 1, nmodes``
* >          ``wq = wf(imode,iq)``
* >          ``WRITE(6633,6632) ryd2mev*wq, 2.0*gamma(imode)*ryd2mev``
* >       ``ENDDO``
* >       ``close(6633)    ``

* > ``* !phonon-electron coupling file``
* > ``*       OPEN(unit=7633, file='./coupling_phonon.elph', access='APPEND',action='WRITE',position='APPEND')``
* > ``*       IF(iq .eq. 1) THEN``
* > ``*          WRITE(7633,'(A)') 'q-point followed by frequency (meV) and el-ph coefficeints for all modes. '``
* > ``*          WRITE(7633,6634) degaussw0*ryd2mev``
* > ``*       ENDIF``
* > ``*       WRITE(7633,6631) xqf(1,iq),xqf(2,iq),xqf(3,iq) ``
* > ``*       DO imode = 1, nmodes``
* > ``*          wq = wf(imode,iq)``
* > ``*          WRITE(7633,6632) ryd2mev*wq, lambda_all(imode,iq,ismear)``
* > ``*       ENDDO``
* > ``*       close(7633)``


* >    ``ENDIF``
* > ``#endif``

* > 6631 FORMAT(f10.4, f10.4,f10.4)
* > 6632 FORMAT(5x,f10.4, f10.4)
* > 6634 FORMAT('Smearing used is ', f10.6, ' meV')

