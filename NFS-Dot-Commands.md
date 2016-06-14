### NFS SPECIAL PURPOSE DOT COMMANDS (FILES)

#### GET LOCALITY

Returns on which media types the file is currently stored.

    USAGE:
    .(get)(<filename>)(locality)

Possible return values:

* ``ONLINE``:                  stored on disks
* ``NEARLINE``:                requires staging or data replication before open succeeds
* ``ONLINE_AND_NEARLINE``:     stored both on disk and tape
* ``UNAVAILABLE``:             not stored on any media (i.e., lost)

    EXAMPLE:
    >> cat ".(get)(test_file-Thu_Oct_23_10:39:37_CDT_2014-109)(locality)"
    >> ONLINE_AND_NEARLINE

#### GET CHECKSUM(S)

Returns a comma-delimited list of type:value pairs for all checksums stored in the database.

    USAGE:
    .(get)(<filename>)(checksum[s])



    EXAMPLE:
    >> cat ".(get)(test_file-Thu_Oct_23_10:39:37_CDT_2014-109)(checksums)"
    >> ADLER32:66300001

#### PIN/STAGE

Allows users to pin or stage files.

    USAGE:
    .(fset)(<filename>)(<operation>)(<duration>)(<units>)

``operation`` can be replaced by:

* ``pin``
* ``stage`` 
* ``bringonline``

These are equivalent options.

``duration`` must be 0 or a positive integer; 0 will unpin the file.

``unit`` can be replaced by:

* ``SECONDS`` 
* ``MINUTES`` 
* ``HOURS`` 
* ``DAYS``

This argument is optional and defaults to ``SECONDS``.

    EXAMPLE 1: Pin file for one minute
    >>touch ".(fset)(test_file-Thu_Oct_23_10:39:37_CDT_2014-109)(pin)(60)"

    EXAMPLE 2: Pin file for two minutes
    >>touch ".(fset)(test_file-Thu_Oct_23_10:39:32_CDT_2014-418)(pin)(2)(MINUTES)"

    EXAMPLE 3: Remove pins on the file
    >> touch ".(fset)(test_file-Thu_Oct_23_10:39:32_CDT_2014-418)(pin)(0)"