| Option  | Values | Description |
| --- | --- | --- |
| EXTENDED_MEDIA_MODE  | OFF\ON  | Turn on and off extended Madia Manager features relates to PulseAudio A2DP and GStreamer  |
| BUILD_SHARED_LIBS  | OFF\ON  | Build shared libraries (DLLs) instead of static library  |
| BUILD_BT_SUPPORT  | OFF\ON  | Bluetooth support  |
| BUILD_USB_SUPPORT  | OFF\ON  | libusb support  |
| BUILD_BACKTRACE_SUPPORT  | OFF\ON  | backtrace support  |
| BUILD_TESTS  | OFF\ON  | Possibility to build and run tests  |
| BUILD_tools  | OFF\ON  | build the xmlwf tool for expat library  |
| BUILD_examples  | OFF\ON  | build the examples for expat library  |
| BUILD_tests  | OFF\ON  | build the tests for expat library  |
| BUILD_shared  | OFF\ON  | build a shared expat library  |
| BSON_LIB  | BSON_LIB-FOUND\NOTFOUND  | Define build bson or not |
| CMAKE_AR  | path  | Path to a program  |
| CMAKE_CXX_FLAGS  | cmake keys  | Flags used by the compiler during all build types  |
| CMAKE_CXX_FLAGS_DEBUG  | cmake keys  | Flags used by the compiler during debug builds  |
| CMAKE_CXX_FLAGS_MINSIZEREL  | cmake keys(-Os -DNDEBUG)  | Flags used by the compiler during release builds for minimum size  |
| CMAKE_CXX_FLAGS_RELEASE  | cmake keys(-O3 -DNDEBUG)  | Flags used by the compiler during release builds  |
| CMAKE_CXX_FLAGS_RELWITHDEBINFO  | cmake keys(-O2 -g -DNDEBUG)  | Flags used by the compiler during release builds with debug info  |
| CMAKE_C_COMPILER  | path  | path to C compiler  |
| CMAKE_C_FLAGS_DEBUG  | cmake keys(-g)  | Flags used by the compiler during debug builds  |
| CMAKE_C_FLAGS_MINSIZEREL  | cmake keys(-Os -DNDEBUG)  | Flags used by the compiler during release builds for minimum size  |
| CMAKE_C_FLAGS_RELEASE  | cmake keys(-O3 -DNDEBUG)  | Flags used by the compiler during release builds  |
| CMAKE_C_FLAGS_RELWITHDEBINFO  | cmake keys(-O2 -g -DNDEBUG)  | Flags used by the compiler during release builds with debug info  |
| CMAKE_EXE_LINKER_FLAGS  | keys for cmake  | Flags used by the linker  |
| CMAKE_INSTALL_PREFIX  | path  | Install path prefix, prepended onto install directories  |
| CMAKE_LINKER  | path  | Path to a program  |
| CMAKE_MAKE_PROGRAM  | path  | Path to a program  |
| CMAKE_NM  | path  | Path to a program  |
| CMAKE_OBJCOPY  | path  | Path to a program  |
| CMAKE_OBJDUMP  | path  | Path to a program  |
| CMAKE_RANLIB  | path  | Path to a program  |
| CMAKE_STRIP  | path  | Path to a program  |
| CMAKE_BUILD_TYPE  | None\Debug\Release\RelWithDebInfo\MinSizeRel  | Choose the type of build  |
| CMAKE_INSTALL_PREFIX  | path (/usr/local)  | Specify the install location  |
| CMAKE_CXX_COMPILER  | compiler (g++-4.9)  | Specify the compilator and it's version |
| CMAKE_SKIP_BUILD_RPATH  | TRUE\FALSE  | Use, i.e. don't skip the full RPATH for the build tree  |
| CMAKE_SYSTEM_NAME  | Linux\QNX  | Specify system name  |
| CMAKE_CONFIGURATION_TYPES  | Debug\Release\RelWithDebInfo\etc.  | This specifies what build types (configurations) will be available  |
| CMAKE_SYSTEM_PROCESSOR  | name  | The name of the CPU CMake is building for  |
| CMAKE_BUILD_WITH_INSTALL_RPATH  | TRUE\FALSE  | Use the install path for the RPATH  |
| COMMON_CONFIGURE_FLAGS  | flags such as (--with-apr=../apr-build)  | Uses for define additional flags to CONFIGURE_FLAGS  |
| CONFIGURE_FLAGS  | flags  | Define the flags for log4cxx  |
| DOXYGEN_FOUND  | OFF\ON  | Specify for generate doxygen directory if its doesn't exist  |
| DOXYGEN_ENABLE_DIAGRAMS  | OFF\ON  | Enable graphical diagram generation  |
| DOXYGEN_ENABLE_DIAGRAMS_PARAM  | "YES"\"NO"  | Enable graphical diagram param  |
| DOXYGEN_EXECUTABLE  | DOXYGEN_EXECUTABLE-FOUND\NOTFOUND  | Doxygen documentation generation tool (http://www.doxygen.org)  |
| NO_REBUILD_3RD_PARTY  | OFF\ON  | If NO that the NO_REBUILD_3RD_PARTY_LOGGER will be set in ON  |
| NO_REBUILD_3RD_PARTY_LOGGER  | OFF\ON  | Define rebuild or not 3rd party logger  |
| APR_INSTALL_PRIVATE_H  | OFF\ON  | Install selected private .h files (for httpd)  |
| FORCE_3RD_PARTY_DBUS  | OFF\ON  | Define rebuild or not 3ed party dbus  |
| EMHASHMAP_LIB  | EMHASHMAP_LIB-FOUND\NOTFOUND  | Path to a library  |
| ENABLE_LOG  | OFF\ON  |Logging feature  |
| GIT_EXECUTABLE  | path  | Git command line client  |
| PYTHON_EXECUTABLE  | path  | Path to a python program  |
| REMOTE_CONTROL  | OFF\ON  | Enable Reverse functionality  |
| TELEMETRY_MONITOR  | OFF\ON  | Enable profiling time test util  |
| CCACHE_FOUND  | CCACHE_FOUND-FOUND\NOTFOUND  | If the cache is found - use CCache for compilation.  |
| ENABLE_LOG  | OFF\ON  | Logging feature  |
| ENABLE_GCOV  | OFF\ON  | gcov code coverage feature  |
| ENABLE_SANITIZE  | OFF\ON  | Sanitize tool  |
| ENABLE_SECURITY  | OFF\ON  | Security Ford protocol protection  |
| ENABLE_HMI_PTU_DECRYPTION  | OFF\ON  | Policy table update parsed by hmi  |
| EXTENDED_MEDIA_MODE  | OFF\ON  | Turn on and off extended Madia Manager features relates to PulseAudio A2DP and GStreamer  |
| EXTENDED_POLICY  | PROPRIETARY\HTTP\EXTERNAL_PROPRIETARY  | Policy mode  |
| SQLITE3_LIBRARY  | library name  | names of allowed sqlite3 library  |
| UDEV_LIBRARIES  | library names | the libraries to link against udev  |
| USE_COTIRE  | OFF\ON  | Use Cotire to speed up build (currently only for commands tests)  |
| USE_GOLD_LD  | OFF\ON  | Use gold linker intead of GNU linker  |
| USE_CCACHE  | OFF\ON  | Turn on\off ccache usage  |
| USE_DISTCC  | OFF\ON  | Turn on\off distributed build_usage  |
| HMI  | web\no  | Choose the HMI type  |
| XML_CONTEXT_BYTES  | nubmer of bytes (1024)  | Define to specify how much context to retain around the current parse point  |
| XML_DTD  | OFF\ON  | Define to make parameter entity parsing functionality available  |
| XML_NS  | OFF\ON  | Define to make XML Namespaces functionality available  |
| OS_TYPE_OPTION  | QNX  | set build process for QNX or not  |
| HMI_TYPE_OPTION  | NONE  | select HMI none or select HTML5 HMI othervice  |
| TARGET_OPTION  | -  | **not used**  |
| MEDIA_MODE_OPTION  | EXTENDED_MEDIA  | select extended media mode  |
| HMI_ADAPTER_OPTION  | MESSAGEBROKER\DBUS  | Selected HMI adapter  |
| ENABLE_TESTS_OPTION  | TESTS_OFF\TESTS_ON  | Unit tests  |
| ENABLE_LOG_OPTION  | LOG_OFF  | Log is turned off  |
| ARCH_TYPE_OPTION  | x86/armv7  | HW architecture defenition  |
| POLICY_OPTION  | -  | **not used**  |
| SECURITY_OPTION  | SEC_OFF  | Security is turned OFF  |
| SNAPSHOT_TAG  | -  | **not used**  |
| TEST_HMI_INTERFACES  | common\buttons\navigation\basic_communication\tts\ui  | interfaces which should be generated from test_interface.xml  |
| HMI_DBUS_API  | OFF\ON  | Support or not HMI Dbus  |
| HMI_JSON_API  | OFF\ON  | Support or not HMI Json  |
| GCOV_FLAGS  | string(-ftest-coverage -fprofile-arcs or empty)  | Configure flags for gcov when the code coverage config is enabled  |
| APU_HAVE_CRYPTO  | OFF\ON  | Crypto support  |
| APU_HAVE_ODBC  | OFF\ON  | Build ODBC DBD driver  |
| APR_HAS_LDAP  | OFF\ON  | LDAP support  |
| LDAP_LIBRARIES  | path to libs  | Path to LDAP libs  |
| XMLLIB_LIBRARIES  | path to libs  | Path to XML libs  |
| APR_BUILD_TESTAPR  | OFF\ON  | Build the test suite  |
| TEST_STATIC_LIBS  | OFF\ON  | Test programs use APR static libraries instead of shared libraries?  |
| APR_HAVE_IPV6  | OFF\ON  | IPv6 support  |
| INSTALL_PDB  | OFF\ON  | Install .pdb files (if generated)  |
| USE_SOURCE_PERMISSIONS  | OFF\ON  | If USE_SOURCE_PERMISSIONS is specified and FILE_PERMISSIONS is not, file permissions will be copied from the source directory structure  |
| MIN_WINDOWS_VER  | "Vista"\etc.  | Minimum Windows version  |

## Path variables

| Variable  | Description |
| --- | --- |
| Boost_INCLUDE_DIR  | path to include dir  | Path to a boost include files  |
| BUILDDIR  | **not used**  |
| CMAKE_SOURCE_DIR | Path to directory with Cmake |
| COMPONENTS_DIR  | Directory with SDL components  |
| SQLITE3_INCLUDE_DIRS  | The Sqlite3 include directory  |
| UDEV_INCLUDE_DIR  | Where to find header files  |
| pugixml_SOURCE_DIR  | Path to pugixml directory  |
| intergen_SOURCE_DIR  | Path to intergen directory  |
| DBUS_LIBS_DIRECTORY  | Path to dbus libs  |
| DBUS_INCLUDE_DIRS  | Path to dbus header files  |
| LOG4CXX_SOURCE_DIRECTORY  | Path to log4cxx source files  |
| LOG4CXX_SOURCE_INCLUDE_DIRECTORY  | Path to log4cxx source headers  |
| LOG4CXX_BUILD_INCLUDE_DIRECTORY  | Path to log4cxx build headers  |
| LOG4CXX_LIBS_DIRECTORY  | Path to log4cxx libraries  |
| LOG4CXX_INCLUDE_DIRECTORY  | Path to log4cxx header files  |
| LOG4CXX_BUILD_DIRECTORY  | Path to log4cxx build directorty  |
| RPATH_DIRECTORIES  | Path to remote_control libs  |
| PROJECT_SOURCE_DIR  | Path to project source code  |
| MAKE_DIRECTORY  | Will create the given directories, also if their parent directories don’t exist yet  |
| PROJECT_BINARY_DIR  | This is the binary directory of the most recent project() command  |
| WORKING_DIRECTORY  | Working directory  |
| GEN_TEST_CHAR_EXE  | Location of gen test exe  |
| CMAKE_CURRENT_SOURCE_DIR  | This the full path to the source directory that is currently being processed by cmake.  |
| ARCHIVE_OUTPUT_DIRECTORY  | Output directory in which to build ARCHIVE target files.  |
| CMAKE_MODULE_PATH  | List of directories specifying a search path for CMake modules to be loaded by the the include() or find_package() commands before checking the default modules that come with CMake.  |
| APR_SYSTEM_LIBS  | Location of apr system libs  |
| APR_INCLUDE_DIRECTORIES  | Location of apr header files  |
| APR_INCLUDE_DIR  ||
| APR_LIBRARIES  ||
| APR_PUBLIC_HEADERS_STATIC  | Location of apr public, static, header files  |
| APR_PUBLIC_HEADERS_GENERATED  | Location of apr generated header files  |
| APR_SOURCES  | Location of apr sources  |
| APR_TEST_SOURCES  | Location of apr test sources  |
| POLICY_PATH  | Path to policy_regular  |
| POLICY_GLOBAL_INCLUDE_PATH  | Global path to policy_regular  |
| POLICY_MOCK_INCLUDE_PATH  | Path to the policy_external  |
| CMAKE_INSTALL_RPATH  | The rpath to use for installed targets  |
| CMAKE_INSTALL_RPATH_USE_LINK_PATH  | Add paths to linker search and installed rpath  |

APR_UTIL_SOURCE_DIRECTORY
APR_UTIL_BUILD_DIRECTORY
APR_UTIL_LIBS_DIRECTORY
EXPAT_SOURCE_DIRECTORY
EXPAT_BUILD_DIRECTORY
MSVC
WIN32
CMAKE_CURRENT_BINARY_DIR
EXPAT_LIBS_DIRECTORY
EXPAT_INCLUDE_DIRECTORY
ENCRYPTION_INCLUDE_DIRECTORY
GMOCK_INCLUDE_DIRECTORY
CMAKE_USE_PTHREADS_INIT
COMPILE_DEFINITIONS
JSONCPP_INCLUDE_DIRECTORY
GTEST_LINKED_AS_SHARED_LIBRARY  |   | Define to 1 when compiling tests that use Google Test as a shared library  |
GSTREAMER_gst_INCLUDE_DIR
GSTREAMER_gstconfig_INCLUDE_DIR
BSON_INCLUDE_DIRECTORY
OPENSSL_INCLUDE_DIRECTORY
MESSAGE_BROKER_INCLUDE_DIRECTORY
TABLE_STRUCT_SOURCES
EVENT_ENGINE_PATHS
EVENT_ENGINE_SOURCE_DIR
MOBILE_COMMANDS_EXCLUDE_PATHS
HMI_COMMANDS_SOURCES
HMI_COMMANDS_SOURCES_JSON
MESSAGE_HELPER_SOURCE_DIR
COMMANDS_SOURCE_DIR
EXCLUDE_PATHS
BOOST_INCLUDE_DIR
QT_HMI
MOBILE_API
RC_SOURCE_DIR
RC_TEST_DIR
RC_COMMANDS_DIR
RC_SOURCES
RC_COMMANDS_SOURCES
PERMISSIONS
OWNER_READ
OWNER_WRITE
OWNER_EXECUTE
GROUP_READ
GROUP_EXECUTE
WORLD_READ
WORLD_EXECUTE

AM_SOURCE_DIR
AM_TEST_DIR
AM_MOCK_DIR






