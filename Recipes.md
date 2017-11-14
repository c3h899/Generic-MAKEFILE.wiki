# Recipes

## all
Default recipe. Invokes the 'info' recipe and compiles the project. Does not recompile unmodified code.

## clean
Purges the compiled project binary and all object files (*.d, *.o) from the project directory. 

## dirs
Constructs the expected source and library directories (mkdir).

## from-source
Cleans project of compiled binaries and all object files, then compiles entire project from source.

## info
Displays simple version information to the console. Specifically, prints target build version, optimization level, target OS, compiler versions, and linker version.