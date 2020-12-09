Main loop timings
=================

|     | PCM | PLM | PPM_H4 | PPM_IH4 | PQM_IH4IH3 | PQM_IH6IH5 |
| --- | --- | --- | ---    | ---     | ---        | ---        |
| Original (main) 0e7af7cd |
| | 0.381 | 0.478 | 0.563 | 0.643 | 0.896 | 3.028 |
| | 0.389 | 0.485 | 0.567 | 0.651 | 0.910 | 2.991 |
| | 0.378 | 0.476 | 0.561 | 0.643 | 0.898 | 2.987 |
| `trial1` f9596eac |
| ACC_NUM_CORES=1 | 0.365 | 0.468 | 0.554 | 0.620 | 0.880 | 2.956 |
|                 | 0.363 | 0.467 | 0.552 | 0.618 | 0.876 | 2.951 |
| ACC_NUM_CORES=2 | 0.188 | 0.242 | 0.296 | 0.334 | 0.466 | 1.527 |
|                 | 0.186 | 0.241 | 0.286 | 0.325 | 0.487 | 1.531 |
| ACC_NUM_CORES=4 | 0.102 | 0.136 | 0.155 | 0.172 | 0.246 | 0.947 |
|                 | 0.101 | 0.136 | 0.156 | 0.173 | 0.249 | 0.929 |
| ACC_NUM_CORES=8 | 0.085 | 0.119 | 0.125 | 0.133 | 0.184 | 0.725 |
| gpu             | 1.041 | 0.840 | 0.797 | 1.054 | 1.502 | 1.820 |
| 'transpose' bfb4b24 |
|                 | 0.693 | 0.830 | 0.933 | 0.997 | 1.338 | 3.411 |

remap_via_sub_cells()
=====================

- `trial1` f9596eac
  - GPU
    - 565ms
    - 227 registers/thread
    - 7.3% occupancy
      - PCM time taken:    1.041 secs
      - PLM time taken:    0.840 secs
      - PPM_H4 time taken:    0.797 secs
      - PPM_IH4 time taken:    1.054 secs
      - PQM_IH4IH3 time taken:    1.502 secs
      - PQM_IH6IH5 time taken:    1.820 secs

- `transpose` bfb4b24  "single kernel"
  - CPU (no multicore)  [reconstruct, remap, mainloop]
    - PCM time taken:    0.084   0.295   0.462 secs
    - PLM time taken:    0.207   0.302   0.592 secs
    - PPM_H4 time taken:    0.296   0.321   0.695 secs
    - PPM_IH4 time taken:    0.357   0.322   0.765 secs
    - PQM_IH4IH3 time taken:    0.650   0.333   1.073 secs
    - PQM_IH6IH5 time taken:    2.771   0.334   3.179 secs
  - GPU
    - 42ms
    - 90 registers/thread
    - 29% occupancy
    - PCM time taken:    0.083   0.326   0.492 secs
    - PLM time taken:    0.207   0.115   0.411 secs
    - PPM_H4 time taken:    0.292   0.139   0.517 secs
    - PPM_IH4 time taken:    0.349   0.125   0.557 secs
    - PQM_IH4IH3 time taken:    0.652   0.150   0.897 secs
    - PQM_IH6IH5 time taken:    2.774   0.156   3.019 secs

- `transpose` 3809284e  "five kernels"
  - CPU (no multicore)
    - PCM time taken:    0.084   0.555   0.722 secs
    - PLM time taken:    0.208   0.569   0.862 secs
    - PPM_H4 time taken:    0.296   0.588   0.974 secs
    - PPM_IH4 time taken:    0.358   0.594   1.038 secs
    - PQM_IH4IH3 time taken:    0.659   0.611   1.354 secs
    - PQM_IH6IH5 time taken:    2.767   0.602   3.453 secs
  - CPU (-acc=multicore) ACC_CPU_CORES=1
    - PCM time taken:    0.084   0.576   0.744 secs
    - PLM time taken:    0.209   0.597   0.893 secs
    - PPM_H4 time taken:    0.300   0.614   1.002 secs
    - PPM_IH4 time taken:    0.358   0.613   1.059 secs
    - PQM_IH4IH3 time taken:    0.667   0.635   1.386 secs
    - PQM_IH6IH5 time taken:    2.823   0.627   3.534 secs
  - CPU (-acc=multicore) ACC_CPU_CORES=2
    - PCM time taken:    0.084   0.417   0.585 secs
    - PLM time taken:    0.208   0.443   0.736 secs
    - PPM_H4 time taken:    0.295   0.449   0.831 secs
    - PPM_IH4 time taken:    0.354   0.447   0.887 secs
    - PQM_IH4IH3 time taken:    0.656   0.473   1.220 secs
    - PQM_IH6IH5 time taken:    2.779   0.498   3.362 secs
  - CPU (-acc=multicore) ACC_CPU_CORES=4
    - PCM time taken:    0.082   0.327   0.491 secs
    - PLM time taken:    0.208   0.337   0.628 secs
    - PPM_H4 time taken:    0.291   0.390   0.767 secs
    - PPM_IH4 time taken:    0.359   0.368   0.812 secs
    - PQM_IH4IH3 time taken:    0.653   0.403   1.144 secs
    - PQM_IH6IH5 time taken:    2.782   0.424   3.293 secs
  - GPU
    - k1: 7ms 44reg 54.7%occ (11% of compute)
    - k2: 26ms 46reg 54.9%occ (45% of compute)
    - k3: 5ms 80reg 37%occ (8% of compute)
    - k4: 16ms 72reg 44%occ (27% of compute)
    - k5: 5ms 56reg 55%occ (9% of compute)
    - PCM time taken:    0.083   0.918   1.083 secs
    - PLM time taken:    0.219   0.748   1.056 secs
    - PPM_H4 time taken:    0.296   0.754   1.125 secs
    - PPM_IH4 time taken:    0.353   0.716   1.132 secs
    - PQM_IH4IH3 time taken:    0.647   0.777   1.499 secs
    - PQM_IH6IH5 time taken:    2.770   0.768   3.605 secs
