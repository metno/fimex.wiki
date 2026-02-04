# Versioning

The fimex-program is considered stable and the releases are those used
in production at met.no. API- and configuration changes are still
likely between two releases.

# Build

Fimex is built using cmake. Some unit tests require extra data which
are distributed separately from the source code due to the file size:
- [version 20220211T1614](https://rgw.met.no/0c541cf629a545769d10585a9ea2043f:unit-test-data/fimex-test-data-20220211T1614.tar.gz), used since fimex 1.7.1
- [version 20200717T0717](https://rgw.met.no/0c541cf629a545769d10585a9ea2043f:unit-test-data/fimex-test-data-20200717T0717.tar.gz)
- [version 20191030T0830](https://rgw.met.no/0c541cf629a545769d10585a9ea2043f:unit-test-data/fimex-test-data-20191030T0830.tar.gz), used since fimex 1.4.1
- [version 20191024T1600](https://rgw.met.no/0c541cf629a545769d10585a9ea2043f:unit-test-data/fimex-test-data-20191024T1600.tar.gz), used since fimex 1.4.0
- [flth00.dat.gz](https://rgw.met.no/0c541cf629a545769d10585a9ea2043f:unit-test-data/flth00.dat.gz), used before version 1.4.0

The is also an R-Wrapper available
[here](https://rgw.met.no/0c541cf629a545769d10585a9ea2043f:documentation/rfimex_0.05.tar.gz).

## Dependencies

Fimex requires at least the following libraries to be installed for compilation:
- c99/c++11 compiler
- [libxml2](http://www.xmlsoft.org) >= 2.5.0
- [proj-4](http://proj.maptools.org) >= 4.4.9
- [udunits](http://www.unidata.ucar.edu/packages/udunits/) >= 2.1.x
- [mi-cpptest](https://github.com/metno/mi-cpptest)
- [mi-programoptions](https://github.com/metno/mi-programoptions)
- [pybind11](https://github.com/pybind/pybind11)

To configure the different file formats or features it requires:
- [NetCDF](http://www.unidata.ucar.edu/software/netcdf/) (netcdf-3 > 3.6)
- [ecCodes](https://software.ecmwf.int/wiki/display/ECC/ecCodes+Home)
- [Log4cpp](http://log4cpp.sourceforge.net/): advanced logging library
- [OpenMP-3.0](http://www.openmp.org/) enable compiler: Parallelization
- [Fortran-2003](http://en.wikibooks.org/wiki/Fortran_2003) compiler (tested with gfortran-4.6 and ifortran-12)

## Optimizations with gcc

The following optimizations have been tried with gcc 4.4 and kd-tree interpolation.

- `-O2` general optimizations like loop-unrolling/inline
- `-mfpmath=sse -msse2` on i386 computers, use math from sse-unit. The built-in FPU is not IEEE conform and performs very slowly (> factor 2) when calculating `sqrt(nan)`. This is already the default on x86_64.
- `-ftree-vectorize -fno-math-errno` gives tiny performance gain through auto-vecotrization. `-fno-math-errno` is required to enable vectorization of intrinsic functions like `sqrt`.
- `-fno-trapping-math -fno-signaling-nans` fimex does not make use of trapping-math or signaling-nans, so this option can safely be switched on. Unfortunately, this does not give any performance gain.
- `-O3` gives no visible performance gain. This should be tested again with newer compiler-versions.
- `-fprofile-generate` / `-fprofile-use` gives a performance gain of ~4%. Since it complicates the build, it is not used by default.

## Parallelization (OpenMP)

Fimex can be build with OpenMP parallelization support with the //configure// option //--enable-openmp//. The following operations are parallelized:

- interpolation: fill2d (good parallelization on z-axis)
- interpolation with coord_nearestneighbor (good parallelization in startup)
