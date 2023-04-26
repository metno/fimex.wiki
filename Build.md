The fimex-program is considered stable and the releases are those used
in production at met.no. API- and configuration changes are still
likely between two releases.

Fimex is built using cmake. Some unit tests require extra data which
are distributed separately from the source code due to the file size:
- [version 20220211T1614](https://rgw.met.no/0c541cf629a545769d10585a9ea2043f:unit-test-data/fimex-test-data-20220211T1614.tar.gz), used since fimex 1.7.1
- [version 20200717T0717](https://rgw.met.no/0c541cf629a545769d10585a9ea2043f:unit-test-data/fimex-test-data-20200717T0717.tar.gz)
- [version 20191030T0830](https://rgw.met.no/0c541cf629a545769d10585a9ea2043f:unit-test-data/fimex-test-data-20191030T0830.tar.gz), used since fimex 1.4.1
- [version 20191024T1600](https://rgw.met.no/0c541cf629a545769d10585a9ea2043f:unit-test-data/fimex-test-data-20191024T1600.tar.gz), used since fimex 1.4.0
- [flth00.dat.gz](https://rgw.met.no/0c541cf629a545769d10585a9ea2043f:unit-test-data/flth00.dat.gz), used before version 1.4.0

The is also an R-Wrapper available
[here](https://rgw.met.no/0c541cf629a545769d10585a9ea2043f:documentation/rfimex_0.05.tar.gz).
