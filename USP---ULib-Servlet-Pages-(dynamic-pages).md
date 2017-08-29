## USP ULib Servlet Page (dynamic pages)
userver offers a wide variety of ways to generate dynamic content we will be looking at USP method.

A USP page is a multi-format document that permits c++ code to be embedded into html.   
This document is then compiled into a shared object library that will be executed by userver.

The document consists of overloaded html comment tags that the USP compiler will extract.

## Tags 
Have a look at the examples in the ulib source directory ULib/src/ulib/net/server/plugin/usp for usage but in very simple terms.

### c++ header file .h
    <!--#declaration
    -->

### c++ code file .cpp
    <!--#code
    UString name = U_STRING_FROM_CONSTANT("World");
    -->

### html template
    <h1>Hello <!--#xmlputs name --></h1>

## Compiling
Once you have written your .usp file it needs to be compiled.
I found it easiest to navigate to the folder where the file.usp was saved and execute the compilation in the shell for 

example:

    cd /srv/http/servlet
    /usr/local/bin/usp_compile.sh test

Please note that usp_compile.sh wants the usp file without the extension.
The shell script will call the relevant programs to generate c++ code from the usp file and finally call gcc and libtool to create a shared library. Any compilation errors will be output to console and no .so file will be generated. 

It would be trivial to execute usp_compile as a custom command from most IDEs.

## Test
Now point your browser to localhost/name_of_usp and userver will execute the USP file.