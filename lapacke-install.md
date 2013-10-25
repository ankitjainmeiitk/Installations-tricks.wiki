Steps:

1. Download LAPACK from http://www.netlib.org/lapack/

2. Extract lapack 

3. cp make.inc.example make.inc

4. sed -i -e 's/..\/..\/librefblas.a/-lf77blas -lcblas -latlas -lgfortran/g' make.inc

5. make (from lapack)

6. make (from lapacke)

7. sudo mkdir -p /usr/local/include/lapack/

8. sudo cp -r lapacke/include/* /usr/local/include/lapack/

9. sudo cp ./*.a /usr/local/lib/

10. sudo vi /usr/local/include/lapack/lapacke.h

Now uncomment the lines saying:

"#define lapack_complex_float std::complex<float>"

"#define lapack_complex_double std::complex<double>"
