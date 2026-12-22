![Sqinn](logo.png "Sqinn")

[![Build Status](https://github.com/cvilsmeier/sqinn/actions/workflows/linux.yml/badge.svg)](https://github.com/cvilsmeier/sqinn/actions/workflows/linux.yml)
[![Build Status](https://github.com/cvilsmeier/sqinn/actions/workflows/windows.yml/badge.svg)](https://github.com/cvilsmeier/sqinn/actions/workflows/windows.yml)
[![Build Status](https://github.com/cvilsmeier/sqinn/actions/workflows/macos.yml/badge.svg)](https://github.com/cvilsmeier/sqinn/actions/workflows/macos.yml)
[![Build Status](https://github.com/cvilsmeier/sqinn/actions/workflows/macos-arm64.yml/badge.svg)](https://github.com/cvilsmeier/sqinn/actions/workflows/macos-arm64.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://opensource.org/license/mit)
[![RFC available](https://img.shields.io/badge/RFC_available-8A2BE2.svg)](https://raw.githubusercontent.com/cvilsmeier/sqinn/refs/heads/master/rfc.txt)


> [!NOTE]
> This work is sponsored by Monibot - Website, Server and Application Monitoring.
> Try out Monibot at [https://monibot.io](https://monibot.io?ref=sqinn).


Sqinn is an alternative to the SQLite C API. Sqinn reads requests from stdin,
forwards the request to SQLite, and writes a response to stdout. It is used in
programming environments that do not allow calling C API functions.

The [SQLite database library](https://www.sqlite.org) is written in C and
provides an API for using it in C/C++. There are many language bindings. If you
cannot or do not want to use one of the available language bindings, and your
programming language allows the creation of subprocesses (fork/exec), an option
might be to communicate with SQLite over stdin/stdout, using Sqinn.

Sqinn provides functions to execute SQL statements and query database rows.

All function calls and the binary protocol used for sending request and
receiving responses is described in [rfc.txt](rfc.txt).

For the Go (Golang) language binding, see <https://github.com/cvilsmeier/sqinn-go>,
for benchmarks, see <https://github.com/cvilsmeier/go-sqlite-bench>.



Compiling
-------------------------------------------------------------------------------

See the included `build.sh` and `build.bat` script for compiling Sqinn. 
I have tested it on the following platforms:

- Debian Linux 12 amd64 (gcc)
- Windows 10 amd64, using MSVC Build Tools (cl.exe)
- Macos 13 amd64 (clang)

The releases page contains a tar file with pre-built binaries for linux-amd64, 
windows-amd64, macos-amd64 and macos-arm64,
see <https://github.com/cvilsmeier/sqinn/releases>.

If you want to compile Sqinn, have gcc/cl.exe/clang installed and follow the steps:

```bash
git clone https://github.com/cvilsmeier/sqinn
cd sqinn
chmod a+x script/*.sh
script/build.sh
```

The build script creates a `bin` subdirectory that the build results go into.
Test it with:

```bash
bin/sqinn test
```

See also <https://github.com/cvilsmeier/sqinn/actions>
for build actions for Linux, Windows and MacOS.
See <https://github.com/cvilsmeier/sqinn/tree/master/.github/workflows>
for the corresponding workflow files.



Command line usage
-------------------------------------------------------------------------------

There isn't really one. Sqinn is not used by humans, it's used by other
programs. That said:

```
$ sqinn
sqinn v2.0.8 - SQLite over stdin/stdout.

Usage:
    sqinn <command> [options...]

The commands are:

    run               Read requests from stdin and write responses to stdout.
    test              Execute selftest and exit.
    version           Print version and exit.
    sqlite            Print SQLite library version and exit.
    help              Print help page and exit.

The options are:

    -db <dbname>      Database name. Default is ":memory:"
    -loglevel <level> Log level: 0=off, 1=info, 2=debug. Default is 0 (off).
    -logfile <file>   Log to a file. Default is empty (no file logging).
                      Note: Logfile is appended and will grow unlimited.
    -logstderr        Log to stderr. Default is off (no stderr logging).
```



Limitations
-------------------------------------------------------------------------------

### Single threaded

Sqinn is single threaded. It serves requests one after another.


### API subset

Sqinn supports only a subset of the many functions that the SQLite C/C++ API
provides. Interruption of SQL operations, incremental blob i/o,
vfs and extension functions are not supported, among others.



Contributing
-------------------------------------------------------------------------------

I have to reject most PRs and feature requests. Why? Because I use sqinn for my
own projects, and I need it to be reliable, fast, reliable, secure, reliable
and easy to maintain. Did I mention reliable?
I cannot include every feature under the sun. Additionally, there are legal
issues that prevent me from using source code from unknown provenance.
I give it away for free, so everybody can adjust it to his or her own needs.



Changelog
-------------------------------------------------------------------------------

### v2.0.10

- SQLite Version 3.55.0 (2026-12-07)

### v2.0.9

- SQLite Version 3.54.1 (2026-10-16)

### v2.0.8

- SQLite Version 3.54.0 (2026-10-09)

### v2.0.7

- Bugfix: handle empty blobs correctly

### v2.0.6

- SQLite Version 3.53.4 (2026-07-24)

### v2.0.5

- SQLite Version 3.53.3 (2026-06-26)

### v2.0.4

- SQLite Version 3.53.0 (2026-04-09)

### v2.0.3

- SQLite Version 3.51.3 (2026-03-13)

### v2.0.2

- SQLite Version 3.51.2 (2026-01-09)

### v2.0.1

- SQLite Version 3.51.0 (2025-11-04)

### v2.0.0

- New I/O protocol
- SQLite Version 3.50.4 (2025-07-30)
