### C headers installed in a non-standard location

If C headers for a required Python library are installed in a non-standard location (for example, because you don't have root access) then installation might fail with an error like this:

```bash
fatal error: numpy/arrayobject.h: No such file or directory compilation terminated.
error: command 'gcc' failed with exit status 1
```

In this case, first find where `arrayobject.h` is stored on your system (for example, by using `locate arrayobject.h`).  (For reference: the standard location is `/usr/include/python2.7/numpy`.  The directory `/usr/include/python2.7` contains lots of `.h` header files and a `numpy` directory which is also full of `.h` files.)  You can now try appending your `C_INCLUDE_PATH` environment variable with the path in which you find `numpy/arrayobject.h` and try building again.

(For reference: [here's the original issue](https://github.com/nilmtk/nilmtk/issues/44) where this problem arose and was solved.)