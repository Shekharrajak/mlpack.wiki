**mlpack** On Windows
=====================

**mlpack**, while not designed with Windows as a specific target, can still be built and run on Windows without too much pain (with some exceptions).  This document details the steps necessary to get mlpack compiled using Microsoft Visual Studio 2015.  (**Currently, mlpack will _only_ build on Visual Studio 2015 and newer because of C++11 support issues**.)

The latest and verified guide how-to build **mlpack 2.0.3** on Windows can be found on the blog of our contributor **keonkim**:
http://keon.io/mlpack-on-windows.html

**Warning**: Some dependencies have been updated; i.e., Boost: the latest version is now 1.61 instead of 1.60.  So you may need to update the instructions accordingly.

Other guides are also on Github; see https://github.com/VespucciProject/MLPACK_for_MSVC, which is not up-to-date right now.

Unfortunately it seems that in some settings, **mlpack** will cause the Visual Studio compiler to issue C1001 errors (internal compiler errors; essentially bugs in the compiler): #219.  One solution is to use the Intel C++ compiler instead of the Visual Studio compiler. Another way on Windows is to use MSYS2 that is providing a precompiled version of mlpack and related dependencies. 

Using **mlpack** in other applications under Visual Studio 2015
--------------------------------------

If you want to write your own application and link **mlpack** against it, you will need to add the include directories of **mlpack** to your project and add mlpack.lib to the libraries you link against.

Let's do it according to **keonkim**'s guide.

### **Prerequisites**

First of all the ```OpenBLAS``` libraries should be copied to ```C:/Windows/System32/``` and those are:

<pre>
~\OpenBLAS.0.2.14.1\lib\native\bin\x64\libgcc_s_seh-1.dll
~\OpenBLAS.0.2.14.1\lib\native\bin\x64\libgfortran-3.dll
~\OpenBLAS.0.2.14.1\lib\native\bin\x64\libopenblas.dll
~\OpenBLAS.0.2.14.1\lib\native\bin\x64\libquadmath-0.dll
</pre>

or

<pre>
~/OpenBLAS.0.2.14.1/lib/native/bin/x32/libgcc_s_seh-1.dll
~/OpenBLAS.0.2.14.1/lib/native/bin/x32/libgfortran-3.dll
~/OpenBLAS.0.2.14.1/lib/native/bin/x32/libopenblas.dll
~/OpenBLAS.0.2.14.1/lib/native/bin/x32/libquadmath-0.dll
</pre>

And also ```libopenblas.dll.a``` from:

<pre>
~/OpenBLAS.0.2.14.1/lib/native/lib/x64/libopenblas.dll.a
</pre>

**Note**: This step is of course optional, but it's easier than including each library as an ```Additional Dependency```.

### **1. Create New Project**

Create new project and paste example code from mlpack tutorials <a href="http://mlpack.org/docs/mlpack-2.0.3/doxygen.php?doc=iodoc.html">"mlpack Input and Output"</a>

<p align="center">
<img src="https://kurg.org/media/windows_build_1.png" alt="Windows build step 1">
</p>

**Warning<sup>1</sup>**: Remember to change ```Solution Configuration``` to ```Debug/Release``` & ```Solution Platform```  to ```x64/x86``` - it's dependent from how mlpack & armadillo was build.

**Warning<sup>2</sup>**: Don't forget to include ```#include "stdafx.h"``` & ```#include <iostream>``` or just copy <a href="http://pastebin.com/Z8HaUZsW">THIS</a> paste.

### **2. Compiler Additional Include Directories**

Go to ```Project``` > ```Properties``` > ```C/C++``` > ```General```and add mlpack, armadillo and boost include directories:

<pre>
~/armadillo-7.400.1/include
~/boost.1.61.0.0/lib/native/include
~/mlpack-2.0.3/build/include
</pre>

<p align="center">
<img src="https://kurg.org/media/windows_build_2.png" alt="Windows build step 2">
</p>

### **3. Compiler Additional Library Directories**

The following folder is optional for easier including all libraries in ```VS15```:

<pre>
C:/projects/libs
</pre>
which consists of:
<pre>
mlpack.lib/dll (depends on how mlpack and armadillo target was compiled)
armadillo.lib/dll (same as above)
~/boost_math_c99-vc140.1.60.0.0/lib/native/address-model-64/lib/*
~/boost_program_options-vc140.1.60.0.0/lib/native/address-model-64/lib/*
~/boost_unit_test_framework-vc140.1.60.0.0/lib/native/address-model-64/lib/*
~/boost_serialization-vc140.1.60.0.0/lib/native/address-model-64/lib/*
~/boost_random-vc140.1.60.0.0/lib/native/address-model-64/lib/*
</pre>

Go to ```Project``` > ```Properties``` > ```Linker``` > ```General``` and add ```C:/projects/libs```

<p align="center">
<img src="https://kurg.org/media/windows_build_3.png" alt="Windows build step 3">
</p>

### **4. Linker Additional Dependencies**

Go to ```Project``` > ```Properties``` > ```Linker``` > ```Input``` and add ```C:/libraries/mlpack.lib```

<p align="center">
<img src="https://kurg.org/media/windows_build_4.png" alt="Windows build step 4">
</p>

**Warning**: Additional Dependencies (```mlpack.lib``` or ```mlpack.dll```) should point to the same ```.lib```/```.dll``` from Additional Library Directories (```C:/libraries/mlpack.lib``` or ```C:/libraries/mlpack.dll```)

### **5. Compile & Run**

Once the program is compiled and run, the output should be:

<pre>
[WARN ] A warning!
[WARN ] Made it!
Press any key to continue . . .
</pre>

<p align="center">
<img src="https://kurg.org/media/windows_build_5.png" alt="Windows build step 5">
</p>

or if you run the program in verbose mode with ```-v``` as an input argument:

<pre>
[INFO ] Some test informational output.
[WARN ] A warning!
[WARN ] Made it!
[INFO ]
[INFO ] Execution parameters:
[INFO ]   help: false
[INFO ]   info: ""
[INFO ]   verbose: true
[INFO ]   version: false
[INFO ]
[INFO ] Program timers:
[INFO ]   some_timer: 0.002928s
[INFO ]   total_time: 0.004584s
Press any key to continue . . .
</pre>

<p align="center">
<img src="https://kurg.org/media/windows_build_6.png" alt="Windows build step 6">
</p>

Setting the ```-v``` option (and others) can be done by going to ```Project``` > ```Properties``` > ```Debugging``` and setting ```Command Arguments```: ```-v```

<p align="center">
<img src="https://kurg.org/media/windows_build_8.png" alt="Windows build step 8">
</p>

Further Thoughts
----------------

Compiling **mlpack** on Windows is a tedious affair.  Maybe your situation does not permit it, but perhaps you should consider using Linux (or another UNIX-like system, such as Mac OS X or FreeBSD or similar)?  In those cases configuring and compiling **mlpack** is as simple as:

```
$ wget http://www.mlpack.org/files/mlpack-1.0.1.tar.gz
$ tar -xzpf mlpack-1.0.1.tar.gz
$ mkdir mlpack/build
$ cd mlpack/build/
$ cmake ../
$ make
```

MSYS2 + QT
----------

If you are getting strange errors linking your QT application with mlpack library as, for example, "undefined reference to `mlpack::Log::Assert(bool, std::string const&)'", try changing your compiler... 

At least in one case it has been reported that using compilers provided with Qt4.8.7 (g++ 4.8.2) & Qt5.5.0 (g++ 4.9.2) fails... while using g++ 5.3.0 was succesfull...


Other Documentation
-------------------

More information might be found in the following Windows-related tickets:

* #613
* #200
* #211
* #212
* #213
* #214
* [A search for Windows](https://github.com/mlpack/mlpack/issues?q=windows)