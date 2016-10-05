## How to build OpenVDB on Windows

- Open CMake to generate MSVC solution
- In CMAKE_CXX_FLAGS_RELEASE and CMAKE_C_FLAGS_RELEASE, replace all /MD with /MT
- In CMAKE_CXX_FLAGS_DEBUG and CMAKE_C_FLAGS_DEBUG, replace all /MDd with /MTd

Name|Value
---|---
BOOST_INCLUDE_DIR|boost/include
ILMBASE_INCLUDE_DIR|openexr/include
ILMBASE_LIBRARY_DIR|openexr/lib/release
TBB_INCLUDE_DIR|tbb/include
TBB_LIBRARY_DIR|tbb/lib/release
USE_MAYA|OFF
ZLIB_INCLUDE_DIR|zlib/include
ZLIB_LIBRARY_DEBUG|zlib/lib/zlibstaticd.lib
ZLIB_LIBRARY_RELEASE|zlib/lib/zlibstatic.lib
