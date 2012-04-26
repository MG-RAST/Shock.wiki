1. add -no_logging option to start-server command. The wish for this was encountered during some performance testing where logging was going to STDOUT.

2. need a server script that execs the shock-server in the background

3. need a message printed to log if server fails to start or if abruptly terminates
  * verify that required arguments to shock-server are present, if not print message and terminate
  * verify that ports are availaboe
  * verify that mongo is running
  * verify that data dir exists and is writable





