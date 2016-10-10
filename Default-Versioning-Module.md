Description
===========

This is a module that introduces two new *global* variables:

1. `default_versioning_forced=<ON|OFF>`

    * Every newly create table is created as system versioned with default `Sys_start` and `Sys_end` fields.

2. `default_versioning_hidden=<ON|OFF>`

    * This flag isn't implemented yet!

    * Hides fields related to System Versioning in statements like: `SHOW CREATE TABLE` or `DESCRIBE ...` .

    * The fact that certain fields are missing in the output of such statements may be confusing so use this flag with extreme care.

When module is loaded then both flags become `ON`, when module is unloaded then both flags become `OFF` and they cannot be displayed or changed, until the module is loaded again.

If flag `default_versioning_hidden` is active then instead of:

        SHOW CREATE TABLE t;
        Table	Create Table
        t	CREATE TABLE `t` (
        `x` int(10) unsigned NOT NULL,
        `sys_trx_start` timestamp(6) NULL GENERATED AS ROW START,
        `sys_trx_end` timestamp(6) NULL GENERATED AS ROW END,
        PERIOD FOR SYSTEM_TIME (`sys_trx_start`, `sys_trx_end`)
        ) ENGINE=MyISAM DEFAULT CHARSET=latin1 WITH SYSTEM VERSIONING

this is displayed:

        SHOW CREATE TABLE t;
        Table	Create Table
        t	CREATE TABLE `t` (
        `x` int(10) unsigned NOT NULL,
        ) ENGINE=MyISAM DEFAULT CHARSET=latin1


Location
========

Source of module is located at:

    plugin/default_versioning/...

Compilation
===========

When building MariaDB, add following flag to cmake:

    -DPLUGIN_DEFAULT_VERSIONING:STRING=DYNAMIC

So commands to compile MariaDB may look this way:

    mariadb_10.2 $ mkdir build && cd build
    mariadb_10.2/build $ cmake -DCMAKE_INSTALL_PREFIX:STRING=/opt/mariadb-10.2  -DCMAKE_BUILD_TYPE:STRING=Debug  -DCMAKE_CXX_FLAGS_DEBUG:STRING="-g -O0"   -DCMAKE_C_FLAGS_DEBUG:STRING="-g -O0" -D SECURITY_HARDENED:BOOL=FALSE -DWITH_DEBUG=true -DPLUGIN_TOKUDB:STRING=NO -DPLUGIN_INNOBASE:STRING=STATIC -DPLUGIN_XTRADB:STRING=DYNAMIC -DWITH_INNOBASE_STORAGE_ENGINE:INTERNAL=ON -DPLUGIN_DEFAULT_VERSIONING:STRING=DYNAMIC ..
    mariadb_10.2/build $ make install

Testing
=======

After MariaDB is compiled, run:

    mariadb_10.2/build $ cd mysql-test
    mariadb_10.2/build/mysql-test $ ./mysql-test-run.pl ../../plugin/default_versioning/mysql-test/default_versioning/default_versioning_forced.test
