![PL/Java](https://raw.github.com/tada/pljava/gh-pages/images/pljava_logo.jpg)

## 2020/05 Breaking news: New `pljava-dev` mailing list address

Hosting arrangements for the `pljava-dev` mailing list have changed. The address is now `pljava-dev@lists.postgresql.org`, the archives can be viewed at https://www.postgresql.org/list/pljava-dev/ and subscriptions and preferences managed at https://lists.postgresql.org/ as with other PostgreSQL community lists. Historical archive content will appear at the new archive location in the near future.

# Welcome to PL/Java

If you have comments or ideas regarding this wiki, please convey them on the
[Mailing List](https://www.postgresql.org/list/pljava-dev/).
A great deal of information can also be found at
the [project information site][phs].

[phs]: https://tada.github.io/pljava/

## Overview

PL/Java is a free add-on module that brings Java™ Stored Procedures, Triggers,
and Functions to the [PostgreSQL™](http://www.postgresql.org/) backend. The
development started late 2003 and the first release of PL/Java arrived in
January 2005. The project is released under the [[PLJava License]] license.

## Features

* Ability to write functions, triggers, user-defined types, ...
    using recent Java versions. (To see the currently-targeted versions,
    please see [the versions page][tvp].)

[tvp]: https://tada.github.io/pljava/build/versions.html

* Standardized utilities (modeled after the SQL 2003 proposal) to install and
    maintain Java code in the database.
* Standardized mappings of parameters and result. Supports scalar and
    composite user-defined types (UDTs), pseudo types, arrays, and sets.
* An embedded, high performance JDBC driver utilizing the internal PostgreSQL
    SPI routines.
* Metadata support for the JDBC driver. Both DatabaseMetaData and
    ResultSetMetaData are included.
* Integration with PostgreSQL savepoints and exception handling.
* Ability to use IN, INOUT, and OUT parameters
* Two language handlers, `javau` (functions not restricted in behavior,
    only superusers can create them) and `java` (functions run under a
    security manager blocking filesystem access, users who can create them
    configurable with `GRANT`/`REVOKE`)
* Transaction and Savepoint listeners enabling code execution when a
    transaction or savepoint is commited or rolled back.

*PL/Java earlier supported GCJ, but targets conventional Java
virtual machines for current development.*

## Documentation

The first stop for *up-to-date* documentation should be the
[project information site][phs].

You may also find useful information via the wiki links below.
Information here will be migrating to the [project information site][phs]
as it is brought up to date.

[[Installation Guide]]  
[[User Guide]]  
[[Contribution Guide]]  

## Resources

*Note: To be sure of running a current PL/Java, please check the
[releases][srcrel] page to see what is current. You may check for any
[[prebuilt packages]] available for your platform. If prebuilt packages are
not available for your platform, or if they are behind the current version,
please consider [Building PL/Java][bpj] using the source here on GitHub.*

The "no longer supported" downloads linked below are quite old and of
chiefly historical interest.

[Source downloads][srcrel]  
[[Prebuilt packages]]  
[No longer supported downloads](https://web.archive.org/web/20161105202944/http://pgfoundry.org/frs/?group_id=1000038)  
[Mailing List](https://www.postgresql.org/list/pljava-dev/)  
Questions tagged `pljava` [on Stack Overflow][soq] (Atom [feed][sof])  
Feed for [changes to this wiki itself](/tada/pljava/wiki.atom)  
[Bug Tracking](/tada/pljava/issues)  
[Older bug tracker at PgFoundry](https://web.archive.org/web/20180216005532/http://pgfoundry.org/tracker/?group_id=1000038)  
[Even older bug tracker at GBorg](https://web.archive.org/web/20071104170322/http://gborg.postgresql.org:80/project/pljava/bugs/buglist.php)  

[bpj]: https://tada.github.io/pljava/build/build.html
[srcrel]: /tada/pljava/releases
[soq]: https://stackoverflow.com/questions/tagged/?tagnames=pljava&sort=newest
[sof]: https://stackoverflow.com/feeds/tag?tagnames=pljava&sort=newest

## Technology

[[Technology in Brief]]  
[[The choice of JNI]]  
