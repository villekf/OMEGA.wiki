This document outlines how to build ArrayFire with Mingw-w64 on Windows. This is necessary if you wish to use implementation 2 on Windows with Octave. It is also necessary if you want use the Mingw-w64 compiler on MATLAB on Windows. Only OpenCL is supported.

## Prerequisites

You'll need [Mingw-w64](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/installer/mingw-w64-install.exe/download) (use x86_64 architecture, the rest shouldn't matter), [CMake](https://cmake.org/download/) (e.g. [3.20.3](https://github.com/Kitware/CMake/releases/download/v3.20.3/cmake-3.20.3-windows-x86_64.msi) was used here), [ArrayFire source](https://github.com/arrayfire/arrayfire), an OpenCL SDK (see [installation help](https://github.com/villekf/OMEGA/wiki/Installation-help#opencl) for details) and [Boost](https://www.boost.org/) (e.g. [1.76.0](https://boostorg.jfrog.io/artifactory/main/release/1.76.0/source/boost_1_76_0.zip)).

Make sure Mingw is in Windows Path (System --> Advanced system settings --> Environment variables --> Path), e.g. `C:\Program Files\mingw-w64\x86_64-8.1.0-posix-seh-rt_v6-rev0\mingw64\bin`.

## Building

1. Have Mingw-w64, CMake and OpenCL installed. Extract the contents of Boost-archive and ArrayFire source. The folder containing ArrayFire source will be referred to as `arrayfire-source`.
2. Open `defines.hpp` in `arrayfire-source\src\backend\common\` and comment (add `\\` in front) lines 31-38 and line 41, i.e. 

```
//#if defined(_WIN32) || defined(_MSC_VER)
//#define __PRETTY_FUNCTION__ __FUNCSIG__
//#if _MSC_VER < 1900
//#define snprintf sprintf_s
//#endif
//#define STATIC_ static
//#define __AF_FILENAME__ (clipFilePath(__FILE__, "src\\").c_str())
//#else
#define STATIC_ inline
#define __AF_FILENAME__ (clipFilePath(__FILE__, "src/").c_str())
//#endif
```
3. Open `defines.h` in `arrayfire-source\include\af\` and comment (add `\\` in front) lines 16-37 and line 46, i.e. 

```
//#if defined(_WIN32) || defined(_MSC_VER)
    // http://msdn.microsoft.com/en-us/library/b0084kay(v=VS.80).aspx
    // http://msdn.microsoft.com/en-us/library/3y1sfaz2%28v=VS.80%29.aspx
//    #ifdef AFDLL // libaf
//        #define AFAPI  __declspec(dllexport)
//    #else
//        #define AFAPI  __declspec(dllimport)
//    #endif

//    // bool
//    #ifndef __cplusplus
//        #define bool unsigned char
//        #define false 0
//        #define true  1
//    #endif
//    #define __PRETTY_FUNCTION__ __FUNCSIG__
//    #define SIZE_T_FRMT_SPECIFIER "%Iu"
//    #define AF_DEPRECATED(msg) __declspec(deprecated( msg ))
//    #if _MSC_VER >= 1800
//        #define AF_HAS_VARIADIC_TEMPLATES
//    #endif
//#else
    #define AFAPI   __attribute__((visibility("default")))
    #include <stdbool.h>
    #define SIZE_T_FRMT_SPECIFIER "%zu"
#if __GNUC__ >= 4 && __GNUC_MINOR > 4
    #define AF_DEPRECATED(msg) __attribute__((deprecated( msg )))
#else
    #define AF_DEPRECATED(msg) __attribute__((deprecated))
#endif
//#endif
```

4. Modify `homography.hpp` in `arrayfire-source\src\backend\opencl\kernel\`, add `#include <cfloat>` on the next line after `#include <vector>`

5. Modify `module_loading_windows.cpp` in `arrayfire-source\src\backend\common\` and switch line 21 `return GetProcAddress(handle, symbolName);` with `return (void *)GetProcAddress(handle, symbolName);`

6. Modify `FindMKL.cmake` (in `arrayfire-source\CMakeModules` folder), lines 164-170 and comment (add # in front) them, i.e.

```
if(WIN32)
#  if(${MSVC_VERSION} GREATER_EQUAL 1900)
#    set(msvc_dir "vc_mt")
 #   set(shared_suffix "_dll")
 #   set(md_suffix "md")
 # else()
 #   message(WARNING "MKL: MS Version not supported for MKL")
 # endif()
endif()
```

7. Modify `platform.cmake` (in `arrayfire-source\CMakeModules` folder), line 26 and comment (add # in front) it, i.e.

`# add_compile_options(/wd4068 /wd4275)`

8. Run CMake-gui. 

9. Select the `arrayfire-source` folder as the source.

10. Select any location for the build, this will be referred later as `arrayfire-build`.

11. Hit Configure, select MinGW Makefiles. You will most likely get an error here.

12. Select Grouped and Advanced. Open section Boost and see if `Boost_INCLUDE_DIR` has a folder. If there is message `Boost_INCLUDE_DIR-NOTFOUND`, go to the next step, otherwise skip to step 14.

13. If you get an error in the previous step, it is most likely because boost was not found. You need to add the main boost-folder to the `Boost_INCLUDE_DIR` in CMake, i.e. the folder that contains `README.md`, `libs` folder, etc.. You can also add this folder to the `Boost_DIR`, but that may not be necessary. After this, hit Configure again.

14. Deselect `AF_BUILD_CPU`, `AF_BUILD_CUDA`, `AF_BUILD_EXAMPLES`, make sure `AF_BUILD_FORGE` is NOT selected and deselect `AF_BUILD_UNIFIED`. Optionally deselect both options in `BUILD`.

15. Modify `CMAKE_INSTALL_PREFIX` to be the folder you want the ArrayFire libraries and headers to be installed in.

16. Hit Configure. This time there should be no errors.

17. Hit Generate.

18. Modify `fft_binary_lookup.cpp` in `arrayfire-build\extern\ocl_clfft-src\src\library\`, comment (add `\\` in front) lines 119-134 and line 142, i.e. 

```
//#ifdef _WIN32
//    std::wstring tmp;
//    tmp.assign(this->m_filename.begin(), this->m_filename.end());
//
//    HANDLE handle = CreateFile(tmp.c_str(), 
//                               GENERIC_WRITE, 
//                               0, // no share with other process
//                               NULL,
//                               CREATE_NEW,
//                               FILE_ATTRIBUTE_NORMAL,
//                               NULL);
//
//    this->m_handle = handle;
//    this->m_successful_creation = (handle != INVALID_HANDLE_VALUE);
//    return this->m_successful_creation;
//#else
    int * fd = new int;
    *fd = open (this->m_filename.c_str(),
                O_CREAT | O_EXCL, 
                S_IRWXU | S_IRGRP | S_IXGRP | S_IROTH | S_IXOTH);
    this->m_handle = fd;
    this->m_successful_creation = (*fd != -1);
    return *fd >= 0;
//#endif
```

19. Run Windows command prompt (`cmd.exe`). You need to run it as an admin if you are installing to a protected folder.

20. Go to the `arrayfire-build` folder (e.g. `cd /d D:\path\to\arrayfire-buid´).

21. Run mingw32-make (e.g. `mingw32-make -j4` will use 4 CPU cores). The process here is practically identical with Linux systems.

23. Run `mingw32-make install`
