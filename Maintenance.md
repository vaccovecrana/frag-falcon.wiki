## Upgrades

When upgrading to a new `flc` release, there may be times in which you will need to delete the `fg_jni.so` shared library until [this issue](https://github.com/vaccovecrana/frag-falcon/issues/12) gets resolved. The shared library contains all the necessary code for VM network management functions.

The shared library will always be located alongside the core `flc` executable.