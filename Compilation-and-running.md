Compiling an ARTIS executable requires a C++ compiler, an MPI library, and GSL library.

In principle, make should be avble detect which object files require recompilation and then link, but it's generally safer to clean and recompile.

`make clean`
`make`


For faster compilation, you might want to allow multiprocess compilation by passing (or setting MAKEFLAGS environment variable to) -jP, where P is the number of processes (generally best to set to the number of cores available).