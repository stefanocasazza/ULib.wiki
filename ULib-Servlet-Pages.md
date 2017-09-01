## ULib Servlet Page (dynamic pages)
A USP page is a multi-format document that permits server executable c++ code to be embedded into html files.   

The document consists of overloaded html comment tags that are compiled into a shared object library that will be called by userver when the relevant usp alias is requested. 

## Tags 
Have a look at the examples in the ulib source directory ULib/src/ulib/net/server/plugin/usp for usage but in very simple terms. (documentation Work In Progress)

### HTML
    Anything that is not enclosed in <!-- ... --> tags is assumed to be HTML
    but html blocks can have placeholders/arguments etc

    <h1>Hello <!--#xmlputs name --></h1>

### header
    <!--#header -->
    Set the response html header variables

### Comments 
    <!--# --> (comment)

### declaration
    <!--#declaration -->  
    declare #includes, classes, functions etc
    Additionally allows the implementation of server side hooks for the following: 
            "static void usp_init_"   // usp_init 
            "static void usp_end_"    // usp_end
            "static void usp_sighup_" // usp_sighup
            "static void usp_fork_"   // usp_fork

    [Example usp](https://github.com/stefanocasazza/ULib/blob/master/src/ulib/net/server/plugin/usp/businesses.usp)
              
### session 
    <!--#session -->
    Allows the declaration of session persistent variables  
    [Strings Example](https://github.com/stefanocasazza/ULib/blob/master/src/ulib/net/server/plugin/usp/strings.usp)
    [Cookie Example](https://github.com/stefanocasazza/ULib/blob/master/src/ulib/net/server/plugin/usp/cookie.usp)
    [Session Example](https://github.com/stefanocasazza/ULib/blob/master/src/ulib/net/server/plugin/usp/session.usp)     
    
### storage
    <!--#storage -->  
    Interact with client local storage 
    refer to:
         UHTTP::getDataStorage()
         UHTTP::putDataStorage()
         USP_STORAGE_VAR_GET(%u,%.*s)
         USP_STORAGE_VAR_PUT(%u,%.*s)

### args
    <!--#args -->
    declare placeholder arguments 
   
    helpful functions:
        UHTTP::isGETorPOST()
        UHTTP::processForm()
    [form example](https://github.com/stefanocasazza/ULib/blob/master/src/ulib/net/server/plugin/usp/hello.usp)

### code 
    <!--#code" --> 
    Generic c++ codeblock instruction flow begins once the service is booted by an incoming request    
    * <!--#vcode --> // validation code must be unique and before all other <--#?code--> tags 
    * <!--#pcode --> // paralleling code (background long running task)
    * <!--#lcode --> // load balancer aware codeblock

    The incoming request is available as a string in the UClientImage_Base::bodyvariable 
    accessible in a code section, plus used by a couple macros in the /include/ulib/net/server/usp_macro.h 

    The output response string is constructed in the UClientImage_Base::wbuffer
    to which a number of macros utilise.  

    * <!--#number --> 
    * <!--#cout -->
    * <!--#puts -->
    * <!--#xmlputs -->
    * <!--#print -->
    * <!--#printfor -->

## Compiling
Once you have written your .usp file it needs to be compiled.

### Manually compile
I found it easiest to navigate to the folder where the file.usp was saved and execute the compilation in the shell for 

example:

    cd /srv/http/servlet
    usp_compile.sh test

The shell script will call the relevant programs to generate c++ code from the usp file and finally call gcc and libtool to create a shared library. Any compilation errors will be output to console and no .so file will be generated. 

### Automatic
UServer will also try to compile any .usp files it finds in the docroot that do not have their associated objects.
Simply paste your usp files in the docroot as you would html and restart userver. On linux UServer can be also be built with inotify support so that the server need not be restarted. 

### IDE integration 
For virtually all IDEs it is trivial to integrate a custom compile step such that usp_compile is called on relevant .usp files, recent versions of usp_compile even support local include directories and external build directories.

example:

    usp_compile.sh -i /home/user/project/include -o /home/user/project/build dynamic_page

[USP-Docroot](https://github.com/ArchNemSyS/USP_Docroot) provides an example project folder with a makefile that will compile and clean an out of source docroot from a folder of source files. 

## Test
Now point your browser to localhost/name_of_usp and userver will execute the USP file.