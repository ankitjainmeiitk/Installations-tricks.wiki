W90/src/parameters.F90  towards the end of function "param_write_chkpt" 
   
   !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!1
   ! ADDED by ANKIT
   118 format(f12.6) 
   open(unit=108, file='./W90ALD.elph', status='REPLACE')
   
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





EPH/src/ephwann_shuffle.f90  before 
"ALLOCATE(do_q(nxqf))
 CALL collect_q_list(do_q, nxqf)
 !
 ! this loops over the fine mesh of q points.
 ! if parallel_k then this is the entire q-list (nxqftot)
 ! if parallel_q then this is nxqftot/npool
 !
 DO iq = 1, nxqf"

!========================================================================================  
   ! MODIFIED by ANKIT
   ! need to write the read file here
   IF (mpime.eq.ionode_id) THEN
   CALL start_clock ( 'epw_write' )
   !FORMAT(f18.9)
   open(unit=1096, file='/scratch/EPW.elph', status='REPLACE',access='stream',buffered='yes',action='write',form='formatted')
   
   ! write scalars first
   write(1096,*) nelec
   write(1096,*) nmodes
   write(1096,*) nrr_q
   write(1096,*) nrr_k
   write(1096,*) nat
   write(1096,*) ntyp
   write(1096,*) nbndsub


   ! irvec, ndegen
   do ik=1,nrr_k
      do nu=1,3
         write(1096,*) irvec(nu,ik)
      end do
   end do
   do iq=1,nrr_q
      write(1096,*) ndegen_q(iq)
   end do
   do ik=1,nrr_k
      write(1096,*) ndegen_k(ik)
   end do

   ! mass and type
   do nu=1,nat
      write(1096,*) ityp(nu)
   end do
   do nu=1,ntyp
      write(1096,*) amass(nu)
   end do

   !epmatw17
   do ibnd=1,nbndsub
      do jbnd=1,nbndsub
         do ik=1,nrr_k
            do iq=1,nrr_q
               do imode=1,nmodes
                  write(1096,*) AIMAG(epmatw17(ibnd,jbnd,ik,iq,imode)*CMPLX(0.0,1.0)) ! real part 
                  write(1096,*) AIMAG(epmatw17(ibnd,jbnd,ik,iq,imode)) ! imaginary part 
               end do
            end do
         end do
      end do
   end do

   ! chw
   do ibnd=1,nbndsub
      do jbnd=1,nbndsub
         do ik=1,nrr_k
            write(1096,*) AIMAG(chw(ibnd,jbnd,ik)*CMPLX(0.0,1.0)) ! real part 
            write(1096,*) AIMAG(chw(ibnd,jbnd,ik)) ! imaginary part 
         end do
      end do
   end do


   ! rdw
   do ibnd=1,nmodes
      do jbnd=1,nmodes
         do ik=1,nrr_q
            write(1096,*) AIMAG(rdw(ibnd,jbnd,ik)*CMPLX(0.0,1.0)) ! real part 
            write(1096,*) AIMAG(rdw(ibnd,jbnd,ik)) ! imaginary part 
         end do
      end do
   end do
   close(1096)

   call system('/bin/mv /scratch/EPW.elph ./')
   CALL stop_clock ( 'epw_write' )
   CALL print_clock ( 'epw_write' )
   endif
   CALL mp_barrier()
   stop
   !......... writing done
   ! nothing will be executed after this
   !========================================================================================  
  
  


EPH/src/ephwann_shuffle.f90 towards the starting of the file
USE ions_base,     ONLY : nat,  ntyp => nsp