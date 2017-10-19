Creating an icc build directory:

```
cmake -DCMAKE_C_COMPILER=/opt/intel/bin/icc -DCMAKE_CXX_COMPILER=/opt/intel/bin/icpc -DCMAKE_C_FLAGS="-gcc-name=gcc-7" -DCMAKE_CXX_FLAGS="-gxx-name=g++-7" ..
```