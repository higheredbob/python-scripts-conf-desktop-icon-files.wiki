# My current compiler uses and configurations

TBD

**gcc related topics**

**ld.gold**

when adding the gold linker to a linux platform, generally these areas need to be checked.
Your makefile configuration file, needs an added entry to reference the linker.
LD=ld.gold
or
LD="/usr/bin/<platform>-ld.gold" 
should look something like x86_64-gnu-linux-ld.gold, however your platform links your src installation of chost and compiler suites to your /bin area
mine is /usr/x86_64-pc-linux-gnu which links its executables to /usr/bin/x86_64-pc-linux-gnu-ld.gold for the gold linker

The flags need to be set, usually in the same makefile configuration file, can also be set globally in the environment.
LDFLAGS="-Wl,-flto=4" or "-Wl,-fuse-linker=ld.gold"
It's really a wise idea to know how your makefile requires formatting to pass on instructions to the linker, some files may just issue the command through your shell, which would remove the need for -Wl, but if the normally active compiler is the one who will hand down the instruction, -Wl, is required, or linking will fail.

if you have binutils-config installed, it needs to be aware of the linker, or linking will fail in some cases.
binutils-config --linker ld.gold
in order for binutils to recognize the linker, it must link in /usr/bin as an LD for the prefix, i.e. <platform>-ld.gold not <platform>-gold.

If your platform doesn't support a global config file, such as gentoo or arch do, then it must be specified in each makefile config, for cmake, gmake, make, etc.

Some distributions require the linker to be passed as plugin, which would look like
LDFLAGS="-Wl,fuse-plugin=gold"

FYI: the -Wl, is capital W and lowercase L, not the number 1, as this would cause failures, and you might think you got the compiler linker incorrect, when it's just the instruction being passed to the linker, that's faulty.

You have to refresh the environment after all is complete, in gentoo this is:
env-update in other distro's it usually can be accomplished opening a new terminal.

**gcc resources**

**clang related topics**
tbd

**clang resources**

[llvm blog](http://blog.llvm.org/)

[building musl-llvm](http://wiki.musl-libc.org/wiki/BuildingLLVM)

[llvm/clang document for a more complete installation than what's on clang](http://chiselapp.com/user/ttmrichter/repository/gng/doc/trunk/output/blog/2016/01-llvm-clang-missing-manual.html)

**additional libraries for compilers**

[fftw](http://www.fftw.org/)

[blis](https://github.com/amd/blis)

[libflame](https://github.com/amd/libflame)

[AMDmathlibrary LibM](http://developer.amd.com/amd-cpu-libraries/amd-math-library-libm/)

[AMDRNG libraries](http://developer.amd.com/amd-cpu-libraries/rng-library/)

[SLEPc](http://slepc.upv.es/download/)

[PETSc](http://www.mcs.anl.gov/petsc/download/index.html)

[Lis](http://www.ssisc.org/lis/index.en.html#download)

[Hypre](https://computation.llnl.gov/projects/hypre-scalable-linear-solvers-multigrid-methods/software)

[GMP](https://gmplib.org/download/gmp/gmp-6.1.2.tar.lz)

[GSL](http://ftpmirror.gnu.org/gsl/)