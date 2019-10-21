# Numpy

* ``numpy.matmul``, ``numpy.dot``, and ``numpy.inner`` is **not supported** due to its nature of invoking bad _system call_ which is blocked by [_seccomp_](https://en.wikipedia.org/wiki/Seccomp).
  * ``@`` operator, which is a [shorthand for ``numpy.dot``](https://numpy.org/devdocs/user/numpy-for-matlab-users.html#long-answer), is also not supported.
  * ``*`` operator between [``matrix``](https://docs.scipy.org/doc/numpy/reference/generated/numpy.matrix.html) [will call ``numpy.dot``](https://github.com/numpy/numpy/blob/143d7135c593d5fe0b769210084b68fcf48da212/numpy/matrixlib/defmatrix.py#L217), hence is also not supported.