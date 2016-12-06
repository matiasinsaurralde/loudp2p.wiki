This spec describes an idea for exchanging data between peers:

- Multiple peers will be launched in the same box, e.g. `127.0.0.1:5001`, `127.0.0.1:5002`, etc.: the seeders.
- A peer will initiate a single-file download: the leecher.
- The seeders will have file system access to the test file, and should be ready to serve its chunks, when the leecher requires.
- The leecher must fetch the test file (different chunks/parts of the file) in a concurrent way, using *all available peers*.
- The leecher must print the data to stdout, as soon as it's received, preserving order!

A few assumptions:

- The leecher will have a hard-coded array of available peers, so no discovery procedures for this PoC!
- The leecher will organize the chunk distribution during the download process, so a hard-coded file size must be used. The chunk distribution could be something like `filesize / number of peers`, the data ranges maybe hard-coded as well.
- The seeders will open an UDP port as soon as they're initialized, when a connection is established data is sent.

How I would like to run this PoC?

Check the test file:
```
$ cat test_file
ABC
POC
XYZ
```

Start the seeders, using different UDP ports:
```
$ ./seeder 5001 &
$ ./seeder 5002 &
$ ./seeder 5003 &
```

Start the leecher and check the stdout:
```
$ ./leecher 5001 5002 5003
ABC
POC
XYZ
$
```