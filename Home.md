# About
This project is intended as a starting point for individuals, such as myself, whom do not want to learn/relearn the GNU tool chain as a barrier to their efforts to engage in programming/software development. While learning these tools is valuable, it is believed that they can provided a prohibitive barrier to those whom are getting started.

This project is derivative of the Makefile published by PJRC: <https://www.pjrc.com/teensy/gcc.html> , however, it is believed this project is sufficiently unique from its parent to warrant independent distribution under a MIT licences.

However, much as changed due to the difference in target platforms.

# Limitations
This project, in its present form, is explicitly intended for C/CPP projects. Further development is desired. An open request to those more knowledgeable than myself to contribute is extended.

# Tools
1. GNU Compiler Collection (GCC)
1. GNU Coreutils (Specifically, date)
1. GNU Find Utilities (Find)
1. GNU Linker (Ld)
1. GNU Make (Make)

# Usage
The Makefile is intended to provide a (rudimentary) starting point:
1. Create a project directory.
2. Copy the published Makefile to said directory.
3. Create 'Libraries' and 'Source' sub-directories within the project directory.
4. Edit the 'BINARY_NAME = ' line of the Makefile to reflect the project name.
5. Place personal code in Source; place libraries in the (optional) Libraries directory.
6. Interact with your project using make commands.

## Test Environments
This project contains comments and work-around that may seem unnecessary. They are made with consideration of the Cygwin environment for Windows users.