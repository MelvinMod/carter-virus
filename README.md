An illustration of a well-known virus modified for the Linux operating system

# What it does?
This program performs three malicious actions to simulate a destructive virus. First , it prints repeating fake error messages to the standard error stream to generate log noise . Then it proceeds to allocate 1KB memory blocks continuously without freeing them until ~500MB of memory is used, causing a deliberate memory leak and exhausting the system’s resources. Finally it tries to delete all files and empty subdirectories directly from the root directory `/` which can corrupt the operating system if it is run with sufficient privileges.
