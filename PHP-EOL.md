## _Supported_ Versions

:blue_book: **http://php.net/supported-versions.php**

- :white_check_mark: **5.6** - Security Support Until **31 Dec 2018**

- :exclamation: 5.3, 5.4, 5.5 - are now all **EOL**'d

----

## _EOL_ - Unsupported Branches 

:blue_book: **http://php.net/eol.php**

#### _Migrating_ from _5.4_ to _5.5_
http://php.net/migration55
- **_Backward Incompatible_** Changes: http://php.net/manual/en/migration55.incompatible.php
    - ``pack()`` and ``unpack()`` changes
    - etc.
- **_Deprecated_** Features: http://php.net/manual/en/migration55.deprecated.php
    - Some ``mcrypt`` functions
    - etc.

#### _Migrating_ from _5.5_ to _5.6_

http://php.net/migration56

- **_Backward Incompatible_** Changes: http://php.net/manual/en/migration56.incompatible.php
    - ``json_decode()`` strictness
    - etc.
- **_Deprecated_** Features: http://php.net/manual/en/migration56.deprecated.php
    - ``iconv`` and ``mbstring`` encoding settings 
    - ``mcrypt`` functions now require valid keys and IVs
    - etc.