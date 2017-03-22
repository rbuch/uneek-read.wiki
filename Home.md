Welcome to the uneek-read wiki!

# Timing Data
## Python Implementation
```
$ time pypy ./uneek.py file1.nsort.sam file2.nsort.sam > /dev/null

real    11m53.617s
user    10m7.141s
sys     1m0.024s
```
## Optimized C++ Implementation
```
$ time ./uneek file1.nsort.sam file2.nsort.sam > /dev/null

real    14m43.006s
user    12m39.607s
sys     1m15.142s
```
## Unoptimized C++ Implementation
```
$ time ./uneek file1.nsort.sam file2.nsort.sam > /dev/null

real    19m57.620s
user    16m25.132s
sys     1m23.710s
```