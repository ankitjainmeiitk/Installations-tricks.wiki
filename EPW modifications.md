W90/src/parameters.F90  towards the end of function "param_write_chkpt" 
   
   !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!1
   ! ADDED by ANKIT
   118 format(f12.6) 
   open(unit=108, file='./W90ALD.chk', status='REPLACE')
   
   ! real lattice vectors
   do i=1,3
      do j=1,3
         write(108,118) real_lattice(i,j)  
      end do
   end do 
   
   ! kpoints
   write(108,*) num_kpts
   do nkp=1,num_kpts
      do j=1,3
         write(108,118) kpt_latt(j,nkp)
      end do
   end do

   ! num_wannier, have_disentangle, num_bands, dis_win_min, dis_win_max
   write(108,*) num_wann
   if(have_disentangled) then
      write(108,*) 1
   else
      write(108,*) 0
   endif
   write(108,*) num_bands
   write(108,118) dis_win_min
   write(108,118) dis_win_max
   write(108,118) cell_volume

   ! mp_grid
   do i=1,3
      write(108,*) mp_grid(i)
   end do
   
   ! eigval
   do i=1,num_bands
      do nkp=1,num_kpts
         write(108,118) eigval(i,nkp)
      end do
   end do

   ! have_dientangled -> write lwindow, ndimwin, real(u_matrix_opt), imag(u_matrix_imag)
    if (have_disentangled) then
        do i=1,num_bands
          do nkp=1,num_kpts
             if(lwindow(i,nkp)) then
               write(108,*) 1
             else
               write(108,*) 0
             endif
          end do
        end do
        do nkp=1,num_kpts
           write(108,*) ndimwin(nkp)  
         end do
         do i=1,num_bands
            do j=1,num_wann
               do nkp=1,num_kpts
                  write(108,118) AIMAG(u_matrix_opt(i,j,nkp)*CMPLX(0.0,1.0))  ! real part
               end do
            end do
         end do
         do i=1,num_bands
            do j=1,num_wann
               do nkp=1,num_kpts
                  write(108,118) AIMAG(u_matrix_opt(i,j,nkp))  ! imaginary part
               end do
            end do
         end do
    endif

   ! u_matrix
   do i=1,num_wann
      do j=1,num_wann
         do k=1,num_kpts
            write(108,118) AIMAG(u_matrix(i,j,k)*CMPLX(0.0,1.0))  ! imaginary part
         end do
      end do
   end do
   do i=1,num_wann
      do j=1,num_wann
         do k=1,num_kpts
            write(108,118) AIMAG(u_matrix(i,j,k))  ! imaginary part
         end do
      end do
   end do
   
   close(108)
   ! ANKIT DONE
   !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!1



EPW/src/selfen_phon.f90 towards the end of function "selfen_phon_fly" just before exiting the "smears" loop 
   ! added by Ankit
   #ifdef __PARA
   IF (my_pool_id == 0) THEN
      6631 FORMAT(f12.6, f12.6,f12.6)
      6632 FORMAT(5x,f12.6, f12.6)
      6634 FORMAT('Smearing used is ', f12.6, ' meV')
      
      ! phonon linewidth file
      OPEN(unit=6633, file='./phonon_width.elph', access='APPEND',action='WRITE',position='APPEND')
      IF(iq .eq. 1) THEN
         WRITE(6633,'(A)') 'q-point followed by frequency (meV) and phonon-linewidths (meV) for all modes. '
         WRITE(6633,6634) degaussw0*ryd2mev
         WRITE(6633,'(A)') 'Please note that phonon-lifetimes are hbar/phonon-linewidths, where phonon-linewidths are written in this file'
      ENDIF
      WRITE(6633,6631) xqf(1,iq),xqf(2,iq),xqf(3,iq) 
      DO imode = 1, nmodes
         wq = wf(imode,iq)
         WRITE(6633,6632) ryd2mev*wq, 2.0*gamma(imode)*ryd2mev
      ENDDO
      close(6633)      
   
      !phonon-electron coupling file
      OPEN(unit=7633, file='./coupling_phonon.elph', access='APPEND',action='WRITE',position='APPEND')
      IF(iq .eq. 1) THEN
         WRITE(7633,'(A)') 'q-point followed by frequency (meV) and el-ph coefficeints for all modes. '
         WRITE(7633,6634) degaussw0*ryd2mev
      ENDIF
      WRITE(7633,6631) xqf(1,iq),xqf(2,iq),xqf(3,iq) 
      DO imode = 1, nmodes
         wq = wf(imode,iq)
         WRITE(7633,6632) ryd2mev*wq, lambda_all(imode,iq,ismear)
      ENDDO
      close(7633)
   
   ENDIF
   #endif
   ! done by ANKIT
