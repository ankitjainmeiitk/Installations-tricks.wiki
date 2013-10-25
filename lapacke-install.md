Steps:

1. Download LAPACK from http://www.netlib.org/lapack/

2. Extract lapack 

3. cp make.inc.example make.inc

4. sed -i -e 's/..\/..\/librefblas.a/-lf77blas -lcblas -latlas -lgfortran/g' make.inc

5. make (from lapack)

6. make (from lapacke)