# Command parameters

## build=
Allows the specification of one of three development builds specifying the amount of development support in the form of compiler and linker behavior. All build selections compile with -Wall. Defaults to 'debug'.


    build=debug
The debug option, additionally, compiles with '-pedantic -Wextra -Wconversion' warnings and '-g3' debugging information. The linker generates both a mapfile and a cross reference table.


    build=internal
The internal option, compiles with only '-g' debugging information. No linker diagnostics are generated.


    build=release
The release option, compiles explicitly with the '-g0' flag producing no debug information. This setting is only recommended for final releases.

## optimize=
Allows the specification of compiler optimization levels. Defaults to O0.

    optimize=O0
Invokes compiler with '-O0' optimization flag.

    optimize=O1
Invokes compiler with '-O1' optimization flag.

    optimize=O2
Invokes compiler with '-O2' optimization flag.

    optimize=O3
Invokes compiler with '-O3' optimization flag.