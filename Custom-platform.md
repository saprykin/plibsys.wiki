# Custom platform
In some cases you may need to create a custom platform (_OS_ + compiler) or tune an existing one. All platform configuration files are located in the `platforms` subdirectory. _CMake_ configuration script forms platform name using `<os>-<compiler>` pattern and tries to load configuration file named `platform.cmake` from the `platforms/<os>-<compiler>` subdirectory. If you want to add a new platform simply create new subdirectory and place configuration file there, and then re-run _CMake_.

## Tuning platform
Every platform configuration file must specify implementation models for the following parts of the library:
* Threading (threads, mutexes, conditional variables).
* IPC (semaphores, shared memory).
* Time profiler.
* Directory iterating.
* Shared library loading.

Additionally (not required by default) you can specify implementation models for the following parts of the library:
* Read-write lock.

### Threading models
Use `PLIBSYS_THREAD_MODEL` _CMake_ variable to define threading model:
* win: Windows native threading model.
* posix: _POSIX_ (pthreads) threading model, uses `pthread_create()` and friends.
* solaris: _Unix International_ threading model found on _Solaris_ and _UnixWare_, uses `thr_create()` and friends.
* os2: _OS/2_ threading model, uses `_beginthread()` and `Dos*` family of calls.
* beos: _BeOS_ threading model, uses `spawn_thread()` and friends.
* atheos: _AtheOS_ threading model found on _AtheOS_-based operating systems, similar to _BeOS_ and also uses `spawn_thread()` and friends, but some calls have different names or parameters, as well as return codes.
* none: Empty implementation.

### IPC models
Use `PLIBSYS_IPC_MODEL` _CMake_ variable to define _IPC_ model:
* win: _Windows_ native _IPC_ model.
* posix: _POSIX IPC_ model, uses `sem_open()`, `shm_open()` and friends.
* sysv: _UNIX System V IPC_ model, uses `semget()`, `shmget()` and friends.
* os2: _OS/2_ model, uses `DosAllocSharedMem()` for shared memory, semaphores are not supported.
* none: Empty implementation.

### Time profiler models
Use `PLIBSYS_TIME_PROFILER_MODEL` _CMake_ variable to define time profiler model:
* win: _Windows_ time profiler model, uses `QueryPerformanceCounter()` call.
* posix: _POSIX_ time profiler model, uses momotonic `clock_gettime()` or `gettimeofday()` calls.
* solaris: _Solaris_ way, uses `gethrtime()`, can be found also on _HP-UX_.
* mach: _OS X_ native way, uses `mach_absolute_time()` call.
* os2: _OS/2_ native way, uses `DosTmrQueryTime()` call.
* beos: _BeOS_ native way, uses `system_time()` call.
* generic: Almost unusable approach based on seconds accuracy using `time()` call.

### Directory iterating models
Use `PLIBSYS_DIR_MODEL` _CMake_ variable to define directory iterating model:
* win: _Windows_ native directory iterating model.
* posix: _POSIX_ approach based on _dirent_ structures and calls.
* os2: _OS/2_ native directory iterating model.
* none: Empty implementation.

### Shared library loading models
Use `PLIBSYS_LIBRARYLOADER_MODEL` _CMake_ variable to define shared library loading model:
* win: _Windows_ library model, uses `LoadLibrary()` call.
* posix: _POSIX_ library model, uses `dlopen()` call.
* os2: _OS/2_ library model, uses `DosLoadModule()` call.
* beos: _BeOS_ library model, uses `load_add_on()` call.
* none: Empty implementation.

### Read-write lock models
By default the same threading model is used for read-write lock implementation. But in some circumstances you may need to use different implementation model for a read-write lock (i.e. when a threading model lacks read-write lock implementation). 
Use `PLIBSYS_RWLOCK_MODEL` _CMake_ variable to override default read-write lock model:
* general: based on mutex and conditional variables.
* none: Empty implementation.

**Attention**: Mixing different threading and read-write lock models other than listed above may lead to unpredictable behaviour. Use it only when you know what are you doing.  

## Additional variables
You can also tune compilation process using the following _CMake_ variables:
* `PLIBSYS_PLATFORM_DEFINES` - compiler definitions.
* `PLIBSYS_PLATFORM_CFLAGS` - compiler flags.
* `PLIBSYS_PLATFORM_LINK_LIBRARIES` - linker libraries.
* `PLIBSYS_PLATFORM_LDFLAGS` - linker flags.