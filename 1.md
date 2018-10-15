# Why the Travis CI build failing?

Because the Makefile2 cause g++ compile the compiler.cpp use the macro myflag  
and the compiler.cpp will [cause g++ compile the compiler.cpp again use the option -Wall and -Werror and]  
get an error and returns the value 1.