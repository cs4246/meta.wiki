# Numpy

* ``numpy.matmul`` and ``numpy.dot`` is **not supported** due to its nature of invoking bad _system call_ which is blocked by [_seccomp_](https://en.wikipedia.org/wiki/Seccomp).